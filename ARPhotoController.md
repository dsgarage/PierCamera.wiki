# ARPhotoController

## 概要
- 撮影ボタンから「AR背景＋3Dオブジェクトのみ」を PNG 保存（UIは一時的に非表示）
- 平面可視化レイヤーは撮影フレームで除外（写真に写さない）
- iOS: **CompositeScreenshot（推奨）** / **NativeCamera（代替）**
- Android: MediaStore で保存（失敗時は `persistentDataPath` フォールバック）

## 必須/推奨コンポーネント
- **AR Camera**（Main Camera 推奨）
  - ARCameraBackground / ARPhotoController / (任意) AROcclusionManager / (任意) OcclusionToggle
- **ARSession**（シーンに1つ／未割当でも自動取得）
- **UI**: 撮影ボタン等は CanvasGroup を使う（本スクリプトが一時非表示にする）

## Inspector 項目
### References (optional)
- **Ar Session**: 未設定なら自動取得
- **Occlusion Toggle**: iOS ネイティブ撮影前後で深度の停止/復帰を安全に行う
- **Capture Camera**: 未設定なら `Camera.main`
### UI Hiding (Method #2)
- **Ui To Hide**: 撮影直前に不可視化する CanvasGroup 群（alpha=0 / interactable=false / blocksRaycasts=false）
- **Allow Concurrent Capture**: 多重保存を避けるため通常は OFF
### iOS Save Mode
- **Ios Save Mode** = CompositeScreenshot（推奨） / NativeCamera（代替）
### Plane Visualization
- **Plane Viz Layer Name**: 平面可視化用レイヤー名（既定 `ARPlaneViz`）。撮影フレームのみ CullingMask から除外

## 使い方（UI接続）
1. 撮影ボタン `OnClick` に `ARPhotoController.Capture()` を割り当て
2. 非表示にしたい UI の `CanvasGroup` を `Ui To Hide` に登録
3. 平面ワイヤーやメッシュを写したくない場合：`ARPlaneViz` レイヤーを作成し、該当オブジェクトに割当

## ランタイム挙動
- **CompositeScreenshot**: UI 一時非表示 → `ARPlaneViz` 除外 → `CaptureScreenshotAsTexture` → PNG 保存 → 復帰
- **iOS NativeCamera**: （任意）`OcclusionToggle.DisableDepthNow()` → `ARSession.enabled=false` → ネイティブ保存 → 復帰 → 次フレームで深度復元
