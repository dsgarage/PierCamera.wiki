# PlaceAvatarOnPlaneOnly

## 概要
- 画面タップでアバターPrefabを**平面ポリゴン内**に配置（UIタップ時は配置無効）
- 可能なら “床” 分類の平面だけに限定（端末が平面分類に対応している場合）
- 任意でアンカー固定（揺れ低減）

## 前提コンポーネント（XR Origin 側）
- **ARRaycastManager**（必須, RequireComponent で自動付与）
- **ARPlaneManager**（推奨）: DetectionMode=Horizontal / Classification（床判定）/ Prefab（任意）
- **ARAnchorManager**（任意）: Anchor 子化で微ブレ低減
- **EventSystem**（必須）
- **UI Canvas**（任意／UI上タップ無効化を使うなら必須）

## Inspector 項目
- **Avatar Prefab**: 配置対象のプレハブ
- **Plane Manager / Anchor Manager**: シーン上の参照（未設定は自動検出を試行）
- **Face UI Manager**: 生成時に `InitializeWithAvatar(avatar)` をコールしてHUD連携
- **Only Horizontal**: 水平面のみ許可（HorizontalUp/Down）
- **Only Floor If Available**: 端末が対応していれば“床”に限定
- **UI Canvas / Touch Block Areas**: UI矩形ヒット時の配置無効化

## 備考
- iOS/ARKit は対応範囲が広め。Android/ARCore は機種/バージョンに依存
