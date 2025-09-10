# FaceUIManager

## 目的
- アバター生成時に FaceController から表情名一覧を取得し、ScrollRect 内にボタンを自動生成
- アバター消失時に HUD を自動非表示＆ボタンクリア
- 撮影時など必要に応じて、HUD 全体の一括表示/非表示（CanvasGroup 制御）

## Inspector 項目
### 参照
- **Hud Group (CanvasGroup)**: HUD 全体の表示/操作可否をまとめて切替
### ScrollRect 一式
- **Scroll Rect**: スクロール領域
- **Content (RectTransform)**: `VerticalLayoutGroup + ContentSizeFitter` 推奨
- **Button Prefab**: Text(UGUI) or TMP_Text どちらでも可。`ButtonFaceAction` が付いていれば `faceName/controller` を自動セット。未付与でも `onClick => SetFace(name, keep:true)` を自動登録
### Editor 用ターゲット（任意）
- **Editor Target Controller**: 固定生成テスト用の FaceController（通常は未使用）

## 使い方 / 連携
- アバター生成直後に `faceUIManager.InitializeWithAvatar(newAvatar)` を呼ぶと、FaceController を取得→ボタン再生成→HUD 表示までを自動実行

## ランタイム挙動
- **Start()**: HUD を非表示（alpha=0 / interactable=false / blocksRaycasts=false）
- **InitializeWithAvatar(newAvatar)**: 表情名リストからボタン自動生成、HUD 表示、スクロールを最上部へ
- **Update()**: avatar 破棄を検知したら HUD 非表示＋ボタンクリア
- **ClearHUD()**: 外部から明示的に非表示にするAPI
