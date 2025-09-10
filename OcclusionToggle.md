# OcclusionToggle

## 目的
- `AROcclusionManager` を通じて環境深度/人物深度/人物ステンシルを安全に ON/OFF 切替

## Inspector 項目
- **Occ**: 対象の `AROcclusionManager`（未設定なら自動取得）
- **Depth When On**: 有効時の Environment Depth 品質（既定: Medium）

## ランタイム動作
- **EnableDepth()**: 環境深度＝ `depthWhenOn`、人物深度/ステンシル＝Fastest（対応時）、OcclusionPreference＝`PreferEnvironmentOcclusion`
- **DisableDepth()**: 環境深度/人物深度/ステンシルを Disabled、OcclusionPreference＝`NoOcclusion`
- **DisableDepthNow()**: 直ちに無効化（OnDisable の二重停止回避を内包）

## 典型設定
- **簡単ON/OFF**: Occ 空、Depth When On＝Medium、UI ボタンから `EnableDepth/DisableDepth`
- **画質優先**: Depth When On＝Best（端末発熱に注意）
- **終了時の安全対策**: `OnApplicationQuit` 等で `DisableDepthNow()` をコール
