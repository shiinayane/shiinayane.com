---
title: "BiliKit Performance Notes: Four Months in Review and the November Round"
published: 2026-11-04
description: "A look back at BiliKit's performance work from July to November, focused on one round in November where Time Profiler traces were broken down item by item: what changed, how much it helped, and what is still unsolved."
tags: [Swift, macOS, AppKit, Performance, Instruments]
category: Engineering
draft: false
lang: en
translationKey: bilikit-performance-notes
series: bilikit-development-notes
seriesOrder: 4
---

BiliKit is a native macOS Bilibili client I write. From the first commit on July 21 to the 1.6.2 release on November 4, the repository has 1,101 commits, and the 1.6.2 installer is 6.13 MiB. The official Mac client is built on Electron; in September its installer, as reported by the official download URL, was about 190 MB.

Performance has been part of this project all along, and almost every stage has related changes. This post first walks through these months in order, then focuses on one round on November 3–4: I recorded a few Time Profiler traces on a Release build, fixed the hot spots one by one with one PR per problem, and all of it went into 1.6.2.

## July to October

### July: setting numbers first, then running spikes

The first place to hit performance problems was danmaku rendering. Before starting, I wrote a spike contract that set three load levels: 20 comments per second only to confirm things displayed correctly, 40 as the target load, and 80 as headroom. Each comment stays on screen for 8 seconds, so the three levels correspond to roughly 160, 320, and 640 objects alive at once. The contract also defined when to stop: if the simplest option, `CATextLayer`, ran smoothly at both the target and headroom levels, no second option would be tried.

The result is in the [first post](/en/posts/native-danmaku-renderer/). The severe stutter came from each layer compositing its own shadow. Once the shadow was drawn into the text content, `CATextLayer` was enough. After that, a 30-minute run at 80 comments per second across 6 segments brought layers and other objects back to zero when it stopped, and the memory samples did not keep climbing from segment to segment.

Around the same time, I also looked at images in the lists. Covers were using SwiftUI's `AsyncImage` then. When the whole view tree was rebuilt, all 50 covers were requested again, but ordinary scrolling away and back mostly did not re-download, and scrolling the list showed no stalls over 250 ms. So until 1.0, the app stayed on `AsyncImage` and did not bring in a third-party image library.

### August: moving the Popular grid and comments to AppKit

The Popular page originally used SwiftUI's `ScrollView + LazyVGrid`. On August 12, I ran a comparison on the real Popular page: the same 50 items, the same build, about 15 seconds of scrolling back and forth on the trackpad for each. After switching to AppKit's `NSCollectionView`, main-thread usage dropped from 35.8% to 29.5%, a 17.6% reduction. Within that, SwiftUI's AttributeGraph, which tracks view dependencies, went from 4347 ms to 97 ms, while AppKit's own scrolling, layout, and event tracking rose from 562 ms to 2727 ms, so part of the work had moved from SwiftUI to AppKit.

The threshold set before the experiment was a 20% drop in main-thread usage, which this did not reach, so the recorded verdict was `Revise`: keep the evidence and pause this round of migration. The next day the Popular page switched to the native grid anyway, on the grounds that the comparison had confirmed AttributeGraph as the main cost and scrolling was clearly smoother.

Looking back, the approach I set up in July was not a good one. Because the numeric thresholds were fixed before each spike, quite a few options that were actually worth adopting were marked `Revise` simply because their numbers fell short of the threshold, and the Popular grid was only one of them. Those verdicts were wrong, and I later dropped this practice of setting numbers first and then running spikes.

With the Popular page on the native grid, the gradient, icons, and text on each cover were changed into persistent layers instead of being redrawn every time they were displayed. Over the same roughly 20 seconds of scrolling, CPU cycles per unit of time dropped by about 39%, with no dropped frames. Most of the remaining cost was in Core Animation, AppKit, and image decoding.

The comments ran into a similar problem. A long comment list in SwiftUI's `ScrollView + LazyVStack` never settled its view updates, and switching to one `NSHostingView` per row with size measurement made re-measuring the whole table take seconds. In the end the whole playback sidebar moved to `NSCollectionView`, and main-thread time in the same scenario went from 9.362 seconds to 7.693 seconds.

At the end of August, I dealt with two more hot spots in comment scrolling. The comment view classes are all marked `@MainActor`, and AppKit reads `isFlipped` frequently during coordinate conversion, checking each time whether it is running on the main thread. Five of these properties only return a constant. Marking them `nonisolated` brought their combined time from about 868 ms down to 49 ms. The change itself is a single keyword:

```diff
 @MainActor
 private final class NativePlaybackCommentRowView: NSView {
-    override var isFlipped: Bool { true }
+    nonisolated override var isFlipped: Bool { true }
```

The other hot spot was the author badges, which now cache the laid-out line of text (`CTLine`) instead of laying it out again on every draw. Across three rounds of 20 seconds of scrolling, main-thread time dropped by about 28%.

### September: danmaku moves to prerendered textures

1.0 shipped on September 5. The same day, danmaku moved from `CATextLayer` to textures prerendered in the background with Core Text and attached to plain `CALayer`s. This change set a group of resource limits: at most 2 background drawing tasks, 640 pending requests, a 32 MiB texture cache, and a 64 MiB budget for on-screen textures. Comments over the limit are simply not shown rather than queued. No formal performance measurement was done at the time; the cost of this part was only measured with probes when texture generation was optimized at the end of October.

### October: when to load, and how much to keep

Most of October's work was about two things: when images start loading, and how much is kept at most.

Comment images used to be requested at full size, typically a few hundred KB each and close to 5MB for large ones. After switching to requesting images scaled to their display size, a 719×724 image went from 217KB to 4.8KB, and a 2276×1280 one from 433KB to 55KB. Opening the preview now shows the already-downloaded scaled image first and swaps in the original when it arrives.

Covers in grids such as Home and Popular were slow to appear, and the problem turned out to be timing. By default AppKit only creates cards for positions inside the visible area, so a cover request started only at the moment its card appeared, and loading the next page waited until the second-to-last row was on screen. Now one extra screen is prepared above and below the visible area, and the next page is requested once the bottom is less than 1.5 screens away.

On October 15, I ran a periodic review, one item of which was resource and memory limits. Image caches now have separate limits per use: up to 160 images and 64 MiB per window, cleared when the system is under memory pressure. Recommendations, Popular, search, and watch history show at most 1,000 items.

A set of changes merged on October 26 came from a "native replacement" review, which looked for hand-written implementations that could be replaced by what the system already provides. Danmaku texture compositing used to be a per-pixel Swift loop; after switching to vImage, each texture went from 753.9 µs to 143.6 µs, and the 1,284 textures generated before and after the change were byte-for-byte identical. Another finding was that Core Animation copies the pixels of every distinct `CGImage` object when committing. Previously, attaching each comment created a new `CGImage` from the texture's pixel data; now the texture is wrapped in a `CGImage` when it is generated in the background and stored in the cache, and multiple comments with the same text share that one object:

```diff
-            let image = Self.makeImage(payload)
@@
-        layer.contents = image
+        layer.contents = payload.image
```

With 200 layers of 205 KB each, commit time went from 30–41 ms to 1–2 ms. These two sets of numbers come from a separate test program and were not remeasured in the app.

The rewrite of danmaku timing also happened in October. It is covered in [another post](/en/posts/danmaku-sync-rewrite/), so I won't repeat it here.

## The November round

After 1.6.1 shipped on November 3, traces still showed stalls when scrolling comments, dragging the sidebar to change its width, and paging through grids.

### How I measured

I recorded Time Profiler traces on my own Mac with a Release build. Time Profiler is the sampling tool in Instruments: at very short intervals it records which function each thread is running, then totals how much time each function took. Each change was recorded once before and once after with the same operation, such as scrolling up and down in the same video with lots of comments, and then I compared these numbers:

- Main-thread busy rate: the share of the recording during which the main thread was working.
- Time per second (ms/s): how many milliseconds a given piece of work took on the main thread for each second of the operation. The two recordings differ in length, so this is what gets compared.
- Stalls: how many times, and for how long, the main thread was occupied continuously for more than 33 ms.

Each problem got its own PR, with a before-and-after table and a note on what was not covered. This round had no threshold for the size of the improvement set in advance. For each item, I first found work in the trace that was wasted or repeated, made the change, recorded again, and confirmed that the cost was gone or clearly smaller.

The hot spots in this round fell into two kinds. One kind was framework default behavior doing work BiliKit has no use for, such as the collection view measuring each item's size, or SwiftUI measuring the intrinsic size of `AVPlayerView`. The other kind was BiliKit repeating the same work itself, such as recomputing row heights for the same width, or reformatting the whole list on every evaluation of `body`.

### Extra measuring on every collection view layout

Every time `NSCollectionView` lays out visible items, it calls the item's `preferredLayoutAttributesFitting(_:)` so the item can report the size it wants. The default implementation passes this request to the item's view, which builds a temporary Auto Layout constraint engine for its entire subtree, computes a size, and throws the engine away.

All of BiliKit's lists decide sizes themselves: the comment sidebar uses a measurement cache, grids use fixed sizes from a compositional layout, and related videos and uploader pages use fixed sizes. The collection view never uses the size the item reports, so this computation is wasted.

The change is in one place: a new item base class that overrides this method and returns the layout's attributes unchanged:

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

All 10 item types now inherit from it, such as the video card in the grids:

```diff
-package final class NativeVideoCollectionItem: NSCollectionViewItem, NativeHoverableCollectionItem,
+package final class NativeVideoCollectionItem: NativeLayoutSizedCollectionItem,
+    NativeHoverableCollectionItem,
     NativeVideoMenuTargetItem
```

Before making the change, I confirmed with a minimal collection view that once the item overrides this method, AppKit no longer asks the item's view.

The trace for scrolling comments:

| | Before (1.6.1) | After |
|---|---|---|
| Main-thread busy rate | 77% | 52% |
| Size measurement | 294 ms/s | about 0 |
| Collection view layout | 338 ms/s | 30 ms/s |

The Home grid, related videos, and uploader pages use the same base class, but their gains were not recorded separately.

### Layer redraws while scrolling comments

After that change, the biggest cost while scrolling comments became layer redraws, about 41% of main-thread time. Broken down, the fixed cost of displaying each layer once accounted for about 70%, since a newly revealed comment row has about 30 subviews that each have to be displayed; custom-drawn views accounted for 29%, of which avatar marks were 14% and author badges 5%; actually drawing text and images was only about 4%.

The identity mark at the bottom right of each avatar (a lightning bolt for verified users, the character 大 for premium members) drew a filled circle and then a symbol or character every time it was displayed, even though every mark of the same kind looks exactly the same. Now one image is rendered and cached for each combination of mark kind, top-level comment or reply, screen scale, and light or dark appearance. The number of combinations is inherently limited, so the cache needs no eviction:

```swift
@MainActor
func image(isReply: Bool, scale: CGFloat, appearance: NSAppearance) -> CGImage? {
    let key = ImageKey(mark: self, isReply: isReply, scale: scale, appearance: appearance.name)
    if let image = Self.images[key] { return image }
    // … draw the circle and glyph once with CGContext, store it in Self.images, and return it
}
```

With `wantsUpdateLayer` turned on for the mark view, AppKit calls `updateLayer()` instead of `draw(_:)`, and that method sets the cached image directly as the layer's contents:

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

| | Before | After |
|---|---|---|
| Main-thread busy rate | 52% | 29% |
| Layer redraws | 211 ms/s | 90 ms/s |
| Stalls over 33 ms | 10, longest 44 ms | 1, 45 ms |

The two scrolling sessions were not at the same speed, and the second was slower, so the per-second numbers cannot be compared directly. Measured as redraw work per newly revealed row, it dropped by about 23%. That figure also includes the effect of another change: comments without images no longer create image cells in advance.

That other change was originally for nested replies. Expanding, paging, or collapsing replies used to tear down every reply row in the panel and rebuild them, and every row created 9 image cells up front whether or not it had images. Now rows are reused by reply ID, and image cells are created only as many as needed. In tests that repeatedly expanded, paged, and collapsed replies, each update went from an average of 79 ms to 24 ms, and stalls over 100 ms went from 5 to 0.

### Dragging the sidebar to change its width

While dragging the divider between the player and the comment column, the width changes every frame. Comment row heights depend on width, so every width change invalidates all row heights already computed. The old approach re-estimated every row height on each change and then immediately started precise measurement in batches of 32 rows. But the width changed again on the next frame, and that batch was thrown away too.

The first step was changing when measurement happens. Rows inside the visible area are measured precisely right away; rows outside it are measured after the width has stayed unchanged for 200 ms. In the function that handles width changes, batch measurement used to be scheduled immediately; now the rows that will be drawn are measured first and the rest is deferred (`refinementSettleDelay` is those 200 ms):

```diff
         if let anchor {
             restore(anchor)
         }
-        scheduleRefinement()
+        refineDisplayedItems(keeping: anchor)
+        scheduleRefinement(after: NativePlaybackSidebarLayout.refinementSettleDelay)
```

After that change, I found that when dragging the sidebar much wider, the lower half of the row just above the visible area overlapped the current comment. The reason is that the collection view creates a few extra item views above and below the visible area, and those items were still laid out at their estimated heights while their content was already drawn at the actual width. So the immediate measurement now covers every row whose view has already been created.

The second step was caching. For the same width, the body height was computed once when measuring the row height and again in each of the following layout passes; the widths of author names and badges do not depend on the row width at all, but were measured again every time. Now body heights are cached by comment ID and width, and the widths of author names and badges are cached by their text. This is the key for the body height cache:

```swift
private struct BodyHeightKey: Hashable {
    let scope: NativePlaybackCommentTextScope
    let commentID: CommentID
    let width: CGFloat
    let failureRevision: Int
}
```

Width is compared exactly, without rounding, because two widths less than half a point apart can still wrap differently. `failureRevision` is incremented when an emote or icon fails to load: the body then falls back to the original text, its height changes, and the previously cached height can no longer be used.

| | Before | Visible rows first | Plus caching |
|---|---|---|---|
| Main-thread busy rate | 83% | 77% | 60% |
| Wasted batch measurement | 28% | 1% | — |
| Comment row geometry | — | 157 ms/s | 42 ms/s |

While dragging, the main thread is still busy about 60% of the time. Most of what remains is SwiftUI re-rendering the player area (17%), layer redraws (15%), and the layout of the collection view and the divider themselves, none of which is in the comment code anymore.

### Grids getting slower the further you page

The grids for Home, Popular, and watch history are wrapped in a SwiftUI view that, inside `body`, converts the whole list into the data each card displays, reformatting view counts, dates, and accessibility labels. Every evaluation of `body` redid all of it, once when a page load started and once when it finished. On the first page that took about 6 ms; after paging past twenty or so pages it grew to about 42 ms, with stalls of 36–53 ms while paging.

Now each card's display data is cached by its position in the list and reused if the item at that position hasn't changed. It is keyed by position rather than ID because not every source's item type can be looked up by ID, and since paging appends to the end, earlier positions stay the same and can be reused as is. Cards show relative times such as "N minutes ago", so cached cards are kept for at most 60 seconds, and the text is at most a minute late. The core of the cache is a single loop:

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

The grid wrapper holds this cache in `@State`, and only one line changed where it is called:

```diff
-            items: Self.makePresentations(content.items),
+            items: cards.cards(for: content.items, make: { Self.makePresentation($0) }),
```

After the change, each evaluation of `body` takes about 1–10 ms, mostly 3–4 ms, and no longer grows with the list. In the same 30 seconds of operations, stalls while paging went from 4 to 0.

### The player

When opening a video, the app used to switch the AVKit control bar's style to hidden while preparing playback, then switch it back once ready. Each time it switched back, AVKit rebuilt the entire control bar, which took about 28–30 ms. Clicks, keyboard input, and VoiceOver were already blocked during preparation, so this step could go: the control bar now stays visible during preparation but cannot be operated. The control bar style is now set once at initialization, and the preparation toggle no longer touches it:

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

Over the same 4 opens, 3 returns, and 13 switches, the total time spent rebuilding the control bar went from 101 ms to 5 ms.

The other change is during playback. On every layout, SwiftUI used Auto Layout to measure the intrinsic size of `AVPlayerView`, and that measurement included the whole set of constraints in AVKit's control bar. Every time the remaining time on the control bar changed, the intrinsic size was invalidated: once per second at 1x, more often at higher speeds, and continuously while dragging the playhead. The player always fills the area the layout gives it and has no use for that size. `AVPlayerView` is placed into SwiftUI through `NSViewRepresentable`, so adding `sizeThatFits` to that wrapper was enough: when both width and height are given, use them directly; if either is missing, SwiftUI is asking for an ideal size, so return nil and let the system measure as before.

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

In addition, ordinary videos used to subscribe to the playback timeline, and each update caused the whole player area to be recomputed; now only supporter-only preview videos subscribe, to show the notice when the preview ends.

While dragging the playhead, main-thread work per second went from 291 ms to 172 ms, and the intrinsic-size measurement dropped to 0. In the same trace, the danmaku code itself took only 1.4–3 ms per second.

## Still unsolved

- When scrolling comments, the fixed cost of displaying each layer is still the bulk of redraw work. Reducing it further means fewer layers per row, but the fade-in of nested replies, avatar fade-in, animated image cells, and body text selection all rely on separate layers, so this needs its own experiment.
- When opening a video, most of the cost is in the first-screen update of the playback sidebar (397 ms and 565 ms in two recordings, depending on the video's comments) and toolbar relayout (about 260 ms).
- Switching sources rebuilds the whole grid; switching back to Home takes about 114 ms. Improving that noticeably would require keeping each source's grid alive, which is an architectural trade-off.
