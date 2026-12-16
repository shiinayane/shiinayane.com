---
title: "macOS 27.3 上 AVPlayerView 控件自动隐藏失效的复现与修复"
published: 2026-12-17
description: "在 macOS 27.3（26C62）上复现 AVPlayerView 的悬停状态残留，分析控制条计时、拖动结束和窗口重新获得焦点时的处理。"
tags: [Swift, macOS, AVKit, AppKit, Sparkle]
category: Engineering
draft: false
lang: zh_CN
translationKey: bilikit-avkit-hover
series: bilikit-development-notes
seriesOrder: 5
---

在 macOS 27.3（26C62）上，视频播放期间，指针经过 `AVPlayerView` 底部控制条后移回画面，控制条和两个上角的控件可能持续显示。[BiliKit #426](https://github.com/shiinayane/BiliKit-Mac/issues/426) 最初报告的是全屏播放，窗口模式下也能复现。触发条件不要求点击、暂停或拖动。

## 最小复现

测试环境为 Apple Silicon、macOS 27.3（26C62）、Xcode 27.3。AppKit 窗口直接使用 `AVPlayerView` 作为 `contentView`，播放本地 H.264 文件。工程未添加自定义覆盖层或鼠标事件处理。计时数字已编码在视频中。

1. 从侧面将指针移入画面中央，避开控制条，保持静止。约 3 秒后控件淡出。
2. 移动指针使控件重新显示，在进度条中部悬停约 1 秒。
3. 将指针移回画面中央，保持静止至少 15 秒。

录屏中，控件在第 6 至 7 秒正常淡出。指针经过进度条后于第 9 秒左右返回画面。到第 35 秒录屏结束时，播放时间仍在推进，控件仍可见。

<video controls muted playsinline preload="metadata" width="1920" height="1144" style="width: 100%; height: auto" aria-label="鼠标经过进度条后，计时继续，控制栏不再隐藏">
  <source src="/bilikit-avkit-hover/AVKitHover.mp4" type="video/mp4">
</video>

<a href="/bilikit-avkit-hover/AVKitHover.zip" download data-no-swup>下载最小工程</a> · <a href="/bilikit-avkit-hover/AVKitHover.mp4" data-no-swup>单独看录屏</a>

## 状态定位

| 操作 | 结果 |
| --- | --- |
| 在同一 `AVPlayer` 上替换 `AVPlayerItem` | 控件持续显示 |
| 保留 `AVPlayer`，替换 `AVPlayerView` | 自动隐藏恢复，再次经过控制条后可复现 |
| 向原视图补发鼠标退出事件 | 悬停标记仍为 `true` |
| 指针离开控制条后清除 `_mouseIsOverControlsView` | 原生计时和淡出恢复 |

BiliKit 按窗口复用播放器视图。离开播放页只会将视图从层级中移除，因此换视频后仍保留异常状态。[1.10.4](https://github.com/shiinayane/BiliKit-Mac/pull/532) 在新视频或分 P 加载成功后，根据 BVID 和 CID 的变化重建视图。全屏和画中画期间延后重建。该方案无法恢复当前视频的自动隐藏。

在异常状态下，隐藏计时器正常到期，指针已离开控制条，但 `AVDesktopPlayerViewContentView` 的 `_mouseIsOverControlsView` 仍为 `true`。实验确认清除该标记即可恢复自动隐藏。AVKit 未清除标记的内部原因尚未确定。

## 悬停状态修正

[1.10.5](https://github.com/shiinayane/BiliKit-Mac/pull/534) 移除了换片重建逻辑。[AVKitControlsHoverFix](https://github.com/shiinayane/BiliKit-Mac/blob/v1.10.5/BiliKitMac/Platform/AVKitControlsHoverFix.swift) 复用弹幕层的 `NSTrackingArea`，在主线程核对指针位置和交互状态。

| 触发条件 | 位置检查 |
| --- | --- |
| `mouseMoved` | 检查指针从控制条移回画面的情况 |
| `mouseExited` | 覆盖指针从进度条直接向下移出播放器的路径 |
| 菜单关闭、全屏切换完成、窗口重新成为键窗口 | 当前事件处理结束后重新读取位置，覆盖指针静止但视图位置改变的情况 |
| 同一窗口的 `leftMouseUp` | 等待原生控件结束拖动后复查 |

移动和退出事件提供窗口坐标。其余回调通过 `mouseLocationOutsideOfEventStream` 读取当前位置。控制条矩形转换到同一坐标系后再判断。

```swift
let point = event?.locationInWindow ?? window.mouseLocationOutsideOfEventStream
let frame = controls.convert(controls.bounds, to: nil)
guard controls.window === window, controls.isDescendant(of: content),
    !frame.isEmpty, !frame.contains(point)
else { return }
```

窗口必须是键窗口且没有附属表单，所有鼠标按键均已松开，`_userInteractionCount` 为零。指针仍在画面内时，额外执行命中测试，排除控制条及其子视图。通过检查后，仅在悬停标记仍为真时将对应字节清零。

```swift
if hovered {
    base.storeBytes(of: UInt8(0), toByteOffset: hoverOffset, as: UInt8.self)
}
```

### 拖动结束

拖动进度条期间，原生隐藏计时器可能已经到期。两次采样中，松手时间分别晚于预定触发时间 1.22 秒和 2.01 秒。此时直接清除悬停标记，控制条可能先于滑块消失，短暂残留一条竖线。

仅当鼠标松开且本次复查清除了残留的悬停标记时，调用 `showControlsTemporarily` 重新启动原生显示计时。快速拖出和按住 4 秒后拖出两组测试中，滑块均在控制条淡出前收起。

### 窗口重新获得焦点

指针悬停在控制条上时用 ⌘Tab 切换应用，将指针移动到返回时对应侧栏的位置，再切回 BiliKit。此时指针已在视频外，`_wantsMouseHiddenOnControlsHide` 仍可能为 `true`。一次采样中，切回约 0.73 秒后，AVKit 调用了 `NSCursor.setHiddenUntilMouseMoves(true)`，侧栏上的指针随控件一起隐藏。

仅清除该标记无法阻止旧计时器到期后再次设置它。在 26C62 上，正常移出播放器时，AVKit 的 `mouseExited:` 调用 `_hideControlsWithTrigger:`，参数为 `2`，同时停止鼠标移动计时器。窗口重新成为键窗口且指针位于视频和弹幕层之外时，补丁清除待处理的隐藏请求，并调用上述方法。复测确认计时器失效，控制条淡出后侧栏指针仍可见。

## 兼容性限制

补丁通过 Objective-C runtime 获取私有实例变量的偏移量，直接写入对象内存。仅在 `kern.osversion` 为 `26C62` 且类、字段类型、偏移范围和对齐检查均通过时启用。调用私有方法前单独核对方法签名。上述检查无法验证其他系统构建中字段的语义或写入副作用。

[Sparkle 更新源](https://github.com/shiinayane/BiliKit-Mac/pull/535) 将 1.10.5 的 `minimumSystemVersion` 和 `maximumSystemVersion` 均设为 `27.3.0`，保留 1.10.4 作为其他受支持系统的更新项。Sparkle 按系统版本号筛选，补丁在运行时按构建号启用。
