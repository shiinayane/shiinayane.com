---
title: "macOS 27.3 で AVPlayerView のコントロールが自動で消えない問題の再現と修正"
published: 2026-12-17
description: "macOS 27.3（26C62）で AVPlayerView にホバー状態が残る条件と、シーク終了時およびウインドウ再アクティブ化時のタイマー処理。"
tags: [Swift, macOS, AVKit, AppKit, Sparkle]
category: Engineering
draft: false
lang: ja
translationKey: bilikit-avkit-hover
series: bilikit-development-notes
seriesOrder: 5
---

macOS 27.3（26C62）では、再生中にポインタが `AVPlayerView` 下部のバーを通って映像に戻ったあとも、バーと左右上部のコントロールが表示されたままになる場合がある。[BiliKit #426](https://github.com/shiinayane/BiliKit-Mac/issues/426) ではフルスクリーンで報告されたが、ウインドウ表示でも再現する。クリック、一時停止、ドラッグは不要。

## 最小構成での再現

検証環境は Apple シリコン、macOS 27.3（26C62）、Xcode 27.3。AppKit のウインドウの `contentView` に直接 `AVPlayerView` を設定し、ローカルの H.264 ファイルを再生する。独自のオーバーレイやマウスイベント処理は追加していない。再生時間の表示は動画に焼き込んである。

1. コントロールを避けて横から映像の中央にポインタを移動し、静止させる。約 3 秒でコントロールが消える。
2. ポインタを動かしてコントロールを再表示し、シークバーの中央に約 1 秒置く。
3. 映像の中央にポインタを戻し、15 秒以上静止させる。

録画では 6〜7 秒でコントロールが一度消える。ポインタがシークバーを通って映像に戻るのは約 9 秒の時点。録画終了時の 35 秒まで再生時間は進み、コントロールは表示されたままだった。

<video controls muted playsinline preload="metadata" width="1920" height="1144" style="width: 100%; height: auto" aria-label="ポインタがシークバーを通ったあとも時計は進むが、コントロールは消えない">
  <source src="/bilikit-avkit-hover/AVKitHover.mp4" type="video/mp4">
</video>

<a href="/bilikit-avkit-hover/AVKitHover.zip" download data-no-swup>再現用の Xcode プロジェクト</a> · <a href="/bilikit-avkit-hover/AVKitHover.mp4" data-no-swup>録画を別に開く</a>

## 状態の切り分け

| 操作 | 結果 |
| --- | --- |
| 同じ `AVPlayer` の `AVPlayerItem` を交換 | コントロールが残る |
| `AVPlayer` を維持して `AVPlayerView` を交換 | 自動で消えるようになるが、再びバーを通ると再発する |
| 元のビューにマウス退出イベントを再送 | ホバー状態が `true` のまま残る |
| バーを離れたあとに `_mouseIsOverControlsView` をクリア | 標準のタイマーとフェードアウトが正常に動作する |

BiliKit はウインドウごとに一つのプレイヤービューを再利用する。再生ページを離れたときはビュー階層から外すだけなので、動画を切り替えても状態が残る。[1.10.4](https://github.com/shiinayane/BiliKit-Mac/pull/532) では、別の動画やパートの読み込みが完了して BVID または CID が変わるとビューを再生成した。フルスクリーンとピクチャ・イン・ピクチャの間は再生成を延期した。この方法では再生中の動画で発生した問題は解消できない。

不具合発生時には、非表示用のタイマーが予定どおり発火し、ポインタがバーの外にあるにもかかわらず、`AVDesktopPlayerViewContentView` の `_mouseIsOverControlsView` が `true` のまま残っていた。この値をクリアすると自動で消えることを確認した。AVKit 内部で値が残る原因は未特定。

## ホバー状態の修正

[1.10.5](https://github.com/shiinayane/BiliKit-Mac/pull/534) ではビューの再生成を廃止した。[AVKitControlsHoverFix](https://github.com/shiinayane/BiliKit-Mac/blob/v1.10.5/BiliKitMac/Platform/AVKitControlsHoverFix.swift) は弾幕ビューの既存の `NSTrackingArea` を利用し、メインスレッドでポインタの位置と操作状態を確認する。

| 契機 | 位置の確認 |
| --- | --- |
| `mouseMoved` | バーから映像内に戻る場合を検出 |
| `mouseExited` | シークバーから真下に移動してプレイヤーの外に出る場合を検出 |
| メニュー操作終了、フルスクリーン切り替え完了、キーウインドウへの復帰 | ポインタが静止したままビューの配置が変わるため、イベント処理後に現在位置を再取得 |
| 同じウインドウの `leftMouseUp` | コントロール側でドラッグ処理が終了してから再確認 |

移動と退出のイベントではウインドウ座標を取得できる。それ以外は `mouseLocationOutsideOfEventStream` で現在位置を取得する。バーの矩形を同じ座標系に変換して判定する。

```swift
let point = event?.locationInWindow ?? window.mouseLocationOutsideOfEventStream
let frame = controls.convert(controls.bounds, to: nil)
guard controls.window === window, controls.isDescendant(of: content),
    !frame.isEmpty, !frame.contains(point)
else { return }
```

対象がキーウインドウでシートがなく、すべてのマウスボタンが離され、`_userInteractionCount` がゼロであることを確認する。ポインタが映像内にある場合はヒットテストでコントロールとその子孫ビューを除外する。条件を満たし、ホバー状態が残っている場合に限り、該当する 1 バイトをゼロにする。

```swift
if hovered {
    base.storeBytes(of: UInt8(0), toByteOffset: hoverOffset, as: UInt8.self)
}
```

### シーク終了時

ドラッグ中に非表示用タイマーの予定時刻を過ぎる場合がある。2 回の計測ではボタンを離した時点でそれぞれ 1.22 秒、2.01 秒超過していた。この時点でホバー状態を解除すると、つまみが引っ込む前にバーが消え、縦線だけが一瞬残る場合があった。

ボタンを離した際の再確認でホバー状態を解除した場合に限り、`showControlsTemporarily` を呼んで表示時間の計測を再開する。すぐにドラッグして離した場合と 4 秒間押してから離した場合のいずれも、バーが消える前につまみが引っ込むことを確認した。

### キーウインドウへの復帰時

ポインタをバーに置いた状態で ⌘Tab で別のアプリに切り替え、BiliKit のサイドバーに相当する位置に移動してから戻る。ポインタが映像の外にあっても `_wantsMouseHiddenOnControlsHide` が `true` のまま残る場合がある。計測例では復帰から約 0.73 秒後に AVKit が `NSCursor.setHiddenUntilMouseMoves(true)` を呼び、コントロールとともにサイドバー上のポインタも消えた。

このフラグだけをクリアしても、既存のタイマーが発火した際に再設定される。26C62 では通常のマウス退出時に AVKit の `mouseExited:` が引数 `2` で `_hideControlsWithTrigger:` を呼び、マウス移動用タイマーも停止する。キーウインドウへの復帰時にポインタが映像と弾幕ビューの両方の外にある場合は、保留中の非表示要求を解除して同じメソッドを呼ぶ。再検証ではタイマーが無効になり、コントロールが消えたあともサイドバー上のポインタが表示された。

## 互換性の制限

この修正は Objective-C ランタイムから非公開のインスタンス変数のオフセットを取得し、オブジェクトのメモリに直接書き込む。`kern.osversion` が `26C62` で、クラス、フィールドの型、オフセットの範囲とアラインメントの検証に通った場合のみ有効になる。非公開メソッドの呼び出し前にはシグネチャを個別に確認する。これらの検証では、別の OS ビルドでのフィールドの意味や書き込みの副作用までは確認できない。

[Sparkle のフィード](https://github.com/shiinayane/BiliKit-Mac/pull/535)では 1.10.5 の `minimumSystemVersion` と `maximumSystemVersion` をともに `27.3.0` とし、ほかの対応 OS 向けに 1.10.4 を残した。Sparkle は OS のバージョン番号で配信対象を絞り込み、BiliKit は実行時にビルド番号で修正の適用可否を判定する。
