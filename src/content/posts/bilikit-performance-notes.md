---
title: "BiliKit 性能优化记录：四个月回顾和 11 月这一轮"
published: 2026-11-04
description: "回顾 BiliKit 从 7 月到 11 月的性能工作，重点记录 11 月按 Time Profiler 逐项拆开的一轮优化：每一项改了什么、前后差多少，以及还没解决的部分。"
tags: [Swift, macOS, AppKit, Performance, Instruments]
category: Engineering
draft: false
lang: zh_CN
translationKey: bilikit-performance-notes
series: bilikit-development-notes
seriesOrder: 4
---

BiliKit 是我写的原生 macOS B 站客户端。从 7 月 21 日第一个提交到 11 月 4 日发布 1.6.2，仓库里有 1101 个提交，1.6.2 的安装包是 6.13 MiB。官方 Mac 客户端基于 Electron，9 月从官方下载地址查到的安装包约 190 MB。

性能是这个项目一直在做的事，几乎每个阶段都有相关的改动。这篇先按时间把这几个月过一遍，再重点写 11 月 3 日到 4 日的一轮：我在 Release 构建上录了几份 Time Profiler，按里面的热点逐项修改，一个问题一个 PR，最后都进了 1.6.2。

## 7 月到 10 月

### 7 月：先定数值再做 spike

最早碰到性能问题的是弹幕渲染。动手之前，我先写了一份 spike 契约，把负载定成三档：每秒 20 条只用来确认能正常显示，40 条是目标负载，80 条是余量。每条弹幕在屏上停 8 秒，三档大约对应 160、320、640 个同时存在的对象。契约也规定了什么时候停：最简单的方案 `CATextLayer` 如果在目标档和余量档都流畅，就不再试第二个方案。

结果在[第一篇](/zh/posts/native-danmaku-renderer/)里写过。严重卡顿来自每个 layer 单独合成的阴影，把阴影画进文字内容以后，`CATextLayer` 就够用了。之后又用每秒 80 条连续跑了 30 分钟、跨 6 个分段，停止后 layer 等对象全部归零，内存采样也没有随分段一直上涨。

同一时期还检查了列表里的图片。当时封面用的是 SwiftUI 的 `AsyncImage`，整棵视图重建时 50 张封面会全部重新请求，但普通的滚出、滚回基本不会重新下载，列表滚动时也没有出现 250 ms 以上的卡顿。所以 1.0 之前一直用 `AsyncImage`，没有引入第三方图片库。

### 8 月：热门网格和评论区换成 AppKit

热门页最早用的是 SwiftUI 的 `ScrollView + LazyVGrid`。8 月 12 日，我在真实的热门页上做了一次对照：同样 50 条数据、同一个构建，各用触控板来回滚动约 15 秒。换成 AppKit 的 `NSCollectionView` 后，主线程占用从 35.8% 降到 29.5%，少了 17.6%。其中 SwiftUI 内部负责追踪视图依赖的 AttributeGraph，从 4347 ms 降到 97 ms，但 AppKit 自己的滚动、布局和事件追踪从 562 ms 升到 2727 ms，有一部分工作是从 SwiftUI 转到了 AppKit。

实验前定的门槛是主线程降 20%，这次没有达到，记录里的结论是 `Revise`，意思是保留这次的证据，暂停这一轮的迁移。第二天热门页还是换成了原生网格，理由是这次对照已经确认主要成本在 AttributeGraph，滚起来也明显更顺。

回头看，7 月定下的这套做法并不理想。先定好数值门槛再做 spike，结果不少其实值得采用的方案，只因为数值改进没到门槛就被判成了 `Revise`，热门网格只是其中一个。这样的判断是不对的，后来我放弃了这种先定数值再做 spike 的方式。

热门页换成原生网格以后，又把封面上的渐变、图标和文字改成常驻的图层，不再每次显示都重画。同样滚动约 20 秒，单位时间的 CPU 周期数下降约 39%，没有出现掉帧。剩下的开销大多在 Core Animation、AppKit 和图片解码里。

评论区也遇到了类似的问题。长评论列表放在 SwiftUI 的 `ScrollView + LazyVStack` 里，视图更新一直收敛不下来；改成每行一个 `NSHostingView` 再测量尺寸，整张表的重新测量又会拖到秒级。最后整个播放侧栏换成了 `NSCollectionView`，同一场景下主线程时间从 9.362 秒降到 7.693 秒。

8 月底又处理了评论区滚动的两个热点。评论区的视图类都标了 `@MainActor`，AppKit 在坐标转换时会频繁读取 `isFlipped`，每读一次都要检查是否在主线程上执行。五个这样的属性只返回常量，标成 `nonisolated` 以后，合计从约 868 ms 降到 49 ms。改动本身只是加一个关键字：

```diff
 @MainActor
 private final class NativePlaybackCommentRowView: NSView {
-    override var isFlipped: Bool { true }
+    nonisolated override var isFlipped: Bool { true }
```

另一个热点是作者徽章，改为缓存排好版的文字行（`CTLine`），不再每次绘制都重新排版。三轮各 20 秒的滚动里，主线程时间少了约 28%。

### 9 月：弹幕改用预先画好的纹理

9 月 5 日发布了 1.0。同一天，弹幕从 `CATextLayer` 换成在后台用 Core Text 预先画好的纹理，挂在普通的 `CALayer` 上。这次改动给资源定了一组上限：最多 2 个后台绘制任务、640 个等待中的请求、32 MiB 的纹理缓存和 64 MiB 的在屏纹理预算。超过上限的弹幕直接不显示，不排队等。当时没有做正式的性能测量，10 月底优化纹理生成时，才用探针测了这部分的开销。

### 10 月：加载时机和内存上限

10 月的工作大多和两件事有关：图片什么时候开始加载，以及最多保留多少。

评论图片原来一律请求原图，单张常见几百 KB，大的接近 5MB。改成按显示尺寸请求缩小后的图片以后，719×724 的图从 217KB 变成 4.8KB，2276×1280 的从 433KB 变成 55KB。打开预览时先显示已经下载好的缩小图，原图到了再替换。

首页、热门这些网格的封面出来得慢，查下来问题在加载时机。AppKit 默认只为视野内的位置创建卡片，卡片露出来那一刻才开始请求封面；翻页要等滚到倒数第二行才触发。现在视野上下各多准备一屏，离底部不到 1.5 屏就请求下一页。

10 月 15 日做了一次定期检查，其中一项是资源和内存上限。图片缓存按用途分开设上限：窗口里最多 160 张、64 MiB，系统内存紧张时清空。推荐、热门、搜索和观看历史最多显示 1000 条。

10 月 26 日合并的一组改动来自一次「原生替代」检查，看哪些手写的实现可以换成系统现成的功能。弹幕纹理合成原来是逐像素的 Swift 循环，换成 vImage 后，每张纹理从 753.9 µs 降到 143.6 µs，改前改后生成的 1284 张纹理逐字节相同。另一项发现是，Core Animation 在提交时会为每个不同的 `CGImage` 对象各拷贝一份像素。原来每挂一条弹幕，都会用纹理的像素数据新建一个 `CGImage`；现在纹理在后台生成时就包成 `CGImage` 存进缓存，同一段文字的多条弹幕共用这一个对象：

```diff
-            let image = Self.makeImage(payload)
@@
-        layer.contents = image
+        layer.contents = payload.image
```

200 个图层、每个 205 KB 时，提交时间从 30–41 ms 降到 1–2 ms。这两组数字来自单独的测试程序，没有在 App 里重测。

弹幕时间同步的重写也在 10 月，写在[另一篇](/zh/posts/danmaku-sync-rewrite/)里，这里不重复。

## 11 月这一轮

11 月 3 日发布 1.6.1 以后，评论区滚动、拖动侧栏改宽度和网格翻页时，trace 里都还能看到卡顿。

### 怎么测

我用 Release 构建在自己的 Mac 上录 Time Profiler。Time Profiler 是 Instruments 里的采样工具，每隔很短的时间记录一次每个线程正在执行哪个函数，最后统计出每个函数占了多少时间。每次修改前后各录一次，做同样的操作，比如在同一个评论很多的视频里上下滚动，然后比较这几项数字：

- 主线程忙碌率：录制期间主线程在工作的时间比例；
- 每秒耗时（ms/s）：每一秒操作里，某一项工作在主线程上花了多少毫秒。两次录制的时长不同，用它来比较；
- 卡顿：主线程连续被占用超过 33 ms 的次数和长度。

每个问题单独提一个 PR，PR 里放前后对比表，并写明哪些情况没有覆盖到。这一轮没有事先定改进幅度的门槛。每一项都是先在 trace 里找到白做或重复做的工作，改完再录一次，确认那部分开销消失或明显变小。

这一轮的热点有两类。一类是框架的默认行为在做 BiliKit 用不上的工作，比如集合视图替每个条目测量尺寸、SwiftUI 测量 `AVPlayerView` 的固有尺寸。另一类是 BiliKit 自己在重复做同样的事，比如同一宽度下反复计算行高、每次 `body` 都重新格式化整张列表。

### 集合视图在每次排版时多做的测量

`NSCollectionView` 每次排可见的条目时，都会调用条目的 `preferredLayoutAttributesFitting(_:)`，让条目报告自己想要的尺寸。默认实现会把这个请求转给条目的视图，视图再为整棵子视图临时建一个 Auto Layout 约束引擎，算出尺寸后丢掉。

BiliKit 的几种列表都是自己决定尺寸的：评论侧栏用测量缓存，网格用组合布局给出的固定尺寸，相关推荐和 UP 主空间是固定尺寸。集合视图拿到条目报告的尺寸以后并不采用，这部分计算等于白做。

改动只有一处。新增一个条目基类，重写这个方法，原样返回布局给的属性：

```swift
@MainActor
open class NativeLayoutSizedCollectionItem: NSCollectionViewItem {
    override open func preferredLayoutAttributesFitting(
        _ layoutAttributes: NSCollectionViewLayoutAttributes
    ) -> NSCollectionViewLayoutAttributes {
        layoutAttributes
    }
}
```

全部 10 种条目都改为继承它，比如网格里的视频卡片：

```diff
-package final class NativeVideoCollectionItem: NSCollectionViewItem, NativeHoverableCollectionItem,
+package final class NativeVideoCollectionItem: NativeLayoutSizedCollectionItem,
+    NativeHoverableCollectionItem,
     NativeVideoMenuTargetItem
```

动手前先用一个最小的集合视图确认过：条目自己重写了这个方法，AppKit 就不会再去问条目的视图。

评论区滚动的 trace：

| | 修改前（1.6.1） | 修改后 |
|---|---|---|
| 主线程忙碌率 | 77% | 52% |
| 测量尺寸 | 294 ms/s | 约 0 |
| 集合视图排版 | 338 ms/s | 30 ms/s |

首页网格、相关推荐和空间列表也用同一个基类，但这几处的收益没有单独录 trace。

### 评论区滚动时的图层重绘

上一项改完以后，评论区滚动时最大的开销变成了图层重绘，约占主线程时间的 41%。把它拆开看：每个图层显示一次的固定开销约占 70%，新露出的一行评论大约有 30 个子视图，要逐个显示一遍；自己绘制的视图占 29%，其中头像角标 14%、作者徽章 5%；真正画文字和图片只占 4% 左右。

头像右下角的身份角标（认证用户是闪电，大会员是「大」字）每次显示都要画一个圆底，再画一个符号或一个字，而同一种角标的画面完全一样。现在按角标种类、根评论还是回复、屏幕倍数和深浅色外观，各渲染一张图缓存起来。这几样的组合数量本身有限，缓存不需要淘汰：

```swift
@MainActor
func image(isReply: Bool, scale: CGFloat, appearance: NSAppearance) -> CGImage? {
    let key = ImageKey(mark: self, isReply: isReply, scale: scale, appearance: appearance.name)
    if let image = Self.images[key] { return image }
    // … 用 CGContext 画一次圆底和字形，存进 Self.images 后返回
}
```

角标视图打开 `wantsUpdateLayer` 以后，AppKit 不再调用 `draw(_:)`，而是调用 `updateLayer()`，在这里直接把缓存的图设成图层内容：

```swift
override var wantsUpdateLayer: Bool { true }

override func updateLayer() {
    guard let layer else { return }
    layer.contentsGravity = .resize
    layer.contents = kind?.image(
        isReply: isReply,
        scale: window?.backingScaleFactor ?? layer.contentsScale,
        appearance: effectiveAppearance
    )
}
```

| | 修改前 | 修改后 |
|---|---|---|
| 主线程忙碌率 | 52% | 29% |
| 图层重绘 | 211 ms/s | 90 ms/s |
| 33 ms 以上的卡顿 | 10 次，最长 44 ms | 1 次，45 ms |

这两次滚动的速度不一样，第二次慢一些，所以每秒的数字不能直接比。按每新露出一行需要的重绘量来算，大约少了 23%。这里面也包括另一个改动的效果：没有图片的评论不再预先建图片格子。

那个改动原本是为楼中楼做的。展开、翻页或收起楼中楼时，回复面板原来会拆掉全部回复行再重建，而且每一行不管有没有图片，都先建好 9 个图片格子。现在按回复 ID 复用行，图片格子用到几个建几个。反复展开、翻页、收起的测试里，每次更新从平均 79 ms 降到 24 ms，100 ms 以上的卡顿从 5 次变成 0 次。

### 拖动侧栏改宽度

拖动播放区和评论栏之间的分隔条时，宽度每一帧都在变。评论的行高跟宽度有关，宽度一变，已经算好的行高就全部作废。原来的做法是每次变化都重新估算所有行高，然后马上开始分批精确测量，每批 32 行。可是下一帧宽度又变了，这批测量也跟着作废。

第一步是改测量的时机。视野里的行当场精确测量，视野外的行等宽度 200 ms 不再变化以后再测。在处理宽度变化的函数里，原来是马上安排分批测量，现在先测会画出来的行，其余的推迟（`refinementSettleDelay` 就是这 200 ms）：

```diff
         if let anchor {
             restore(anchor)
         }
-        scheduleRefinement()
+        refineDisplayedItems(keeping: anchor)
+        scheduleRefinement(after: NativePlaybackSidebarLayout.refinementSettleDelay)
```

改完后又发现，大幅拖宽时视野上方那一行的下半截会压到当前的评论上。原因是集合视图会在视野上下多建一些条目视图，这些条目仍按估算的高度排版，内容却已经按实际宽度画了出来。所以当场测量的范围扩大到了所有已经建出视图的行。

第二步是缓存。同一个宽度下，测量行高时算一遍正文高度，之后的几轮布局又各算一遍；作者名和徽章的宽度与行宽无关，却每次都重新量。现在按评论 ID 和宽度缓存正文高度，按文字缓存作者名和徽章的宽度。正文高度缓存的键是这样的：

```swift
private struct BodyHeightKey: Hashable {
    let scope: NativePlaybackCommentTextScope
    let commentID: CommentID
    let width: CGFloat
    let failureRevision: Int
}
```

宽度按原值比较，不取整，因为相差不到半点的两个宽度也可能换行不同。`failureRevision` 在表情或图标加载失败时递增：这时正文会退回原文，高度跟着变，之前缓存的高度就不能再用了。

| | 修改前 | 视野内先测 | 再加缓存 |
|---|---|---|---|
| 主线程忙碌率 | 83% | 77% | 60% |
| 作废的分批测量 | 28% | 1% | — |
| 评论行几何计算 | — | 157 ms/s | 42 ms/s |

拖动时主线程仍有约 60% 的时间在忙，剩下的主要是播放区 SwiftUI 的重新渲染（17%）、图层重绘（15%），以及集合视图和分隔条自己的排版，已经不在评论的代码里了。

### 网格越往下翻越慢

首页、热门和观看历史的网格外面包着一层 SwiftUI 视图，它在 `body` 里把整张列表转换成卡片要显示的数据，播放量、日期、读屏标签都要重新格式化。`body` 每次重新计算都会全部重做一遍，翻页开始和结束时各算一次。第一页时一次约 6 ms，翻到二十多页以后涨到约 42 ms，翻页时出现 36–53 ms 的卡顿。

现在按列表位置缓存每张卡片的显示数据，同一位置的条目没变就沿用。按位置而不是按 ID，是因为各来源的条目类型不都能按 ID 取；翻页是在末尾追加，前面的位置不变，正好可以直接沿用。卡片上有「N 分钟前」这样的相对时间，所以缓存最多保留 60 秒，文字最多晚一分钟更新。缓存的核心就是一个循环：

```swift
package func cards(
    for sources: [Source],
    make: (Source) -> NativeVideoCardPresentation
) -> [NativeVideoCardPresentation] {
    let now = Date()
    var next: [Entry] = []
    next.reserveCapacity(sources.count)
    for (index, source) in sources.enumerated() {
        if entries.indices.contains(index) {
            let entry = entries[index]
            if entry.source == source, now.timeIntervalSince(entry.createdAt) < Self.maximumAge
            {
                next.append(entry)
                continue
            }
        }
        next.append(Entry(source: source, card: make(source), createdAt: now))
    }
    entries = next
    return next.map(\.card)
}
```

网格包装用 `@State` 持有这个缓存，调用的地方只改了一行：

```diff
-            items: Self.makePresentations(content.items),
+            items: cards.cards(for: content.items, make: { Self.makePresentation($0) }),
```

改完以后，每次 `body` 约 1–10 ms，多数在 3–4 ms，不再随列表变长。同样 30 秒的操作里，翻页时的卡顿从 4 次变成 0 次。

### 播放器

打开视频时，原来准备播放期间会先把 AVKit 控制条的样式切成不显示，准备好再切回来。每次切回来，AVKit 都会重建整套控制条，约 28–30 ms。准备期间本来已经屏蔽了点击、键盘和读屏，所以这一步可以去掉：控制条在准备期间照常显示，只是不能操作。控制条样式改成只在初始化时设一次，准备播放的开关里不再碰它：

```diff
         super.init(frame: .zero)
         delegate = self
+        controlsStyle = .default
@@
     func setPlaybackPreparationBlocked(_ blocked: Bool) {
         let stateChanged = blocksNativePlaybackInteraction != blocked
         blocksNativePlaybackInteraction = blocked
-        controlsStyle = PlayerPlaybackPreparationPolicy.controlsStyle(
-            blocksNativePlaybackInteraction: blocked
-        )
         setAccessibilityHidden(blocked)
         keyboardShortcuts.setKeyboardInputEnabled(!blocked)
```

在同样的 4 次打开、3 次返回、13 次切换里，重建控制条的时间合计从 101 ms 降到 5 ms。

另一处在播放过程中。SwiftUI 每次布局都会通过 Auto Layout 测一遍 `AVPlayerView` 的固有尺寸，这次测量连带 AVKit 控制条的整套约束。控制条上的剩余时间每变一次，固有尺寸就失效一次：1 倍速时每秒一次，倍速时更频繁，拖动进度条时连续变化。播放器总是铺满布局分给它的区域，用不着这个尺寸。`AVPlayerView` 是通过 `NSViewRepresentable` 放进 SwiftUI 的，给这个包装加一个 `sizeThatFits` 就够了：宽和高都确定时直接采用；有一个没定，说明 SwiftUI 在问理想尺寸，就返回 nil，交回系统去量。

```swift
func sizeThatFits(
    _ proposal: ProposedViewSize,
    nsView: NativePlayerHostView,
    context: Context
) -> CGSize? {
    guard let width = proposal.width, let height = proposal.height else { return nil }
    return CGSize(width: width, height: height)
}
```

另外，普通视频原来也订阅播放时间线，每次刷新都会让整个播放器区域重新计算一遍；现在只有充电试看的视频订阅，用来显示试看结束的提示。

拖进度条时，主线程每秒的工作从 291 ms 降到 172 ms，测量固有尺寸的部分降为 0。同一份 trace 里，弹幕代码本身每秒只占 1.4–3 ms。

## 还没解决的

- 评论区滚动时，每个图层显示一次的固定开销仍是重绘的大头。要再降，就得减少每行的图层数，但楼中楼淡入、头像淡入、动图格子和正文选择都依赖独立的图层，需要单独试一次。
- 打开视频时，开销主要在播放侧栏的首屏更新（两次分别是 397 ms 和 565 ms，取决于视频的评论）和工具栏重排（约 260 ms）。
- 切换来源时网格要整个重建，切回首页约 114 ms。要明显改善，得让各个来源的网格常驻，这是一个架构上的取舍。
