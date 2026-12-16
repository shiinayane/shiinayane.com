---
title: "AVPlayerView controls fail to auto-hide on macOS 27.3"
published: 2026-12-17
description: "Reproduction and analysis of stale hover state in AVPlayerView on macOS 27.3 (26C62), including timer behavior after scrubbing and app switching."
tags: [Swift, macOS, AVKit, AppKit, Sparkle]
category: Engineering
draft: false
lang: en
translationKey: bilikit-avkit-hover
series: bilikit-development-notes
seriesOrder: 5
---

On macOS 27.3 (26C62), moving the pointer over the bottom bar of an `AVPlayerView` and back into the video during playback can leave the bar and both upper control groups visible. [BiliKit #426](https://github.com/shiinayane/BiliKit-Mac/issues/426) reported the issue in full screen. It also occurs in a window, without clicking, pausing or dragging.

## Minimal reproduction

The test used Apple silicon, macOS 27.3 (26C62) and Xcode 27.3. An AppKit window hosts an `AVPlayerView` directly as its `contentView` and plays a local H.264 file. The sample has no custom overlays or mouse handlers. The playback clock is encoded in the video.

1. Enter the video from the side, avoiding the controls. Leave the pointer in the center. The controls fade after about three seconds.
2. Move the pointer to reveal the controls and hover over the middle of the timeline for about one second.
3. Return the pointer to the center of the video and leave it stationary for at least 15 seconds.

In the recording the controls fade at 6–7 seconds. After crossing the timeline, the pointer returns to the video at approximately 9 seconds. At the end of the recording (35 seconds), playback is still advancing and the controls remain visible.

<video controls muted playsinline preload="metadata" width="1920" height="1144" style="width: 100%; height: auto" aria-label="The clock keeps running but the controls stay up after the pointer crosses the timeline">
  <source src="/bilikit-avkit-hover/AVKitHover.mp4" type="video/mp4">
</video>

<a href="/bilikit-avkit-hover/AVKitHover.zip" download data-no-swup>Download the sample project</a> · <a href="/bilikit-avkit-hover/AVKitHover.mp4" data-no-swup>Open the recording</a>

## Isolating the state

| Operation | Result |
| --- | --- |
| Replace the `AVPlayerItem` on the same `AVPlayer` | Controls remain visible |
| Keep the `AVPlayer` and replace the `AVPlayerView` | Auto-hide resumes until the pointer crosses the bar again |
| Send another mouse exit event to the original view | Hover flag remains `true` |
| Clear `_mouseIsOverControlsView` after the pointer leaves the bar | Native timing and fade resume |

BiliKit reuses one player view per window. Leaving the playback page detaches the view, preserving its state across videos. [Version 1.10.4](https://github.com/shiinayane/BiliKit-Mac/pull/532) recreated the view when a newly loaded video or part changed the BVID or CID. Replacement was deferred during full screen and Picture in Picture. This left the current video affected.

In the affected view, the hide timer fired on schedule and the pointer was outside the bar, but `_mouseIsOverControlsView` on `AVDesktopPlayerViewContentView` remained `true`. Clearing the flag restored auto-hide. The internal cause of the stale value remains undetermined.

## Correcting hover state

[Version 1.10.5](https://github.com/shiinayane/BiliKit-Mac/pull/534) removed view replacement. [AVKitControlsHoverFix](https://github.com/shiinayane/BiliKit-Mac/blob/v1.10.5/BiliKitMac/Platform/AVKitControlsHoverFix.swift) uses the existing `NSTrackingArea` on the scrolling comment overlay and checks pointer position and interaction state on the main thread.

| Trigger | Position check |
| --- | --- |
| `mouseMoved` | Pointer moves from the bar into the picture |
| `mouseExited` | Pointer moves directly down from the timeline out of the player |
| Menu tracking ends, a full-screen transition completes or the window becomes key | Read the current position after event processing to account for changes in view geometry under a stationary pointer |
| `leftMouseUp` in the same window | Recheck after the native control finishes tracking the drag |

Movement and exit events supply window coordinates. Other callbacks read `mouseLocationOutsideOfEventStream`. The control bar bounds are converted to the same coordinate system.

```swift
let point = event?.locationInWindow ?? window.mouseLocationOutsideOfEventStream
let frame = controls.convert(controls.bounds, to: nil)
guard controls.window === window, controls.isDescendant(of: content),
    !frame.isEmpty, !frame.contains(point)
else { return }
```

The window must be key with no attached sheet, all mouse buttons must be up and `_userInteractionCount` must be zero. For positions inside the video, a hit test also excludes the controls and their descendants. Once the checks pass, the patch clears the byte only if the hover flag is still set.

```swift
if hovered {
    base.storeBytes(of: UInt8(0), toByteOffset: hoverOffset, as: UInt8.self)
}
```

### End of scrubbing

The native hide timer can expire during a drag. In two samples, mouse-up occurred 1.22 and 2.01 seconds after the scheduled fire time. Clearing the hover flag at that point could hide the bar before the scrubber retracted, briefly leaving a vertical line visible.

The patch calls `showControlsTemporarily` to restart native timing only when a mouse-up check clears a stale hover flag. In tests with a quick drag and a four-second hold, the scrubber retracted before the bar faded.

### Window reactivation

With the pointer over the bar, switch apps using ⌘Tab, move the pointer to a position over BiliKit’s sidebar and switch back. The pointer is outside the video, but `_wantsMouseHiddenOnControlsHide` can remain `true`. In one trace AVKit called `NSCursor.setHiddenUntilMouseMoves(true)` about 0.73 seconds after reactivation, hiding the pointer over the sidebar as the controls faded.

Clearing the flag alone leaves the previous timer free to set it again. On build 26C62 a normal exit from the player invokes `_hideControlsWithTrigger:` with argument `2` from AVKit’s `mouseExited:`. This also stops the mouse movement timer. When the window becomes key again and the pointer is outside both the video and the overlay, the patch clears the pending hide request and invokes the same method. Retesting confirmed that the timer was invalidated and the pointer remained visible after the controls faded.

## Compatibility limits

The patch obtains private instance variable offsets from the Objective-C runtime and writes directly into object memory. It requires `kern.osversion` to equal `26C62` and checks the class, field types, offset bounds and alignment. Private method signatures are checked separately before invocation. These checks cannot establish field semantics or side effects on other OS builds.

The [Sparkle feed](https://github.com/shiinayane/BiliKit-Mac/pull/535) sets both `minimumSystemVersion` and `maximumSystemVersion` to `27.3.0` for 1.10.5 and retains 1.10.4 for other supported systems. Sparkle filters by OS version. BiliKit checks the OS build at runtime.
