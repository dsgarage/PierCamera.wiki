# React Native 開発環境セットアップ

Unity as a Library (UaaL) と React Native を統合するための開発環境セットアップガイド。

## 前提条件

### 必要な環境

| ツール | バージョン | 用途 |
|--------|-----------|------|
| Node.js | v22.18.0 | JavaScript ランタイム |
| npm | 10.9.3 | パッケージマネージャー |
| Xcode | 26.1.1 | iOS 開発環境 |
| CocoaPods | 1.15.2 | iOS 依存関係管理 |
| Watchman | 2025.11.10.00 | ファイル変更監視（推奨） |

### Watchman のインストール

React Native のファイル変更監視を高速化するため、Watchman のインストールを推奨します：

```bash
brew install watchman
```

## React Native プロジェクトの作成

### 1. プロジェクトの初期化

```bash
cd /Users/daisuketsukada/Documents/dsgarageUnity/arCam
npx @react-native-community/cli@latest init arCamRN
```

### 2. iOS 依存関係のインストール

```bash
cd arCamRN/ios
pod install
```

## プロジェクト構成

```
/Users/daisuketsukada/Documents/dsgarageUnity/arCam/
├── arCamRN/                     # React Native プロジェクト
│   ├── ios/                     # iOS プロジェクト
│   │   ├── arCamRN.xcworkspace # Xcode で開くファイル（重要！）
│   │   ├── Podfile             # CocoaPods 設定
│   │   └── Pods/               # iOS 依存関係
│   ├── android/                 # Android プロジェクト
│   │   ├── app/
│   │   └── build.gradle
│   ├── App.tsx                  # メインアプリコンポーネント
│   ├── index.js                 # エントリーポイント
│   ├── package.json             # npm 依存関係
│   └── node_modules/            # Node.js パッケージ
└── Assets/                      # 既存の Unity プロジェクト
```

## セットアップ詳細

### React Native 0.82.1 の特徴

- **JavaScript エンジン**: Hermes（高速起動、メモリ効率向上）
- **アーキテクチャ**: New Architecture 有効
  - Fabric（新しいレンダリングシステム）
  - TurboModules（ネイティブモジュールの改善）
- **対応プラットフォーム**: iOS & Android

### インストールされた依存関係

CocoaPods で 76 個の依存関係をインストール：
- React Native コア
- Hermes エンジン
- Fabric コンポーネント
- react-native-safe-area-context

## 重要な注意事項

### Xcode での開発

⚠️ **必ず `arCamRN.xcworkspace` を使用すること**

- ❌ `arCamRN.xcodeproj` は使用しない
- ✅ `arCamRN.xcworkspace` を開く

CocoaPods を使用しているため、ワークスペースファイルを使わないとビルドエラーになります。

### CocoaPods について

React Native 0.82.1 では `pod install` が非推奨の警告が表示されますが、現時点では正常に動作します。将来的に以下のコマンドへの移行が推奨されています：

- Expo を使用: `npx expo run:ios`
- Community CLI を使用: `yarn ios` または `npx react-native run-ios`

### New Architecture の互換性

New Architecture が有効なため、古いライブラリで互換性の問題が発生する可能性があります。
ライブラリ追加時は New Architecture 対応を確認してください。

## アプリの起動方法

### iOS シミュレーターで起動

```bash
cd /Users/daisuketsukada/Documents/dsgarageUnity/arCam/arCamRN
npm start
# 別のターミナルで
npx react-native run-ios
```

または

```bash
cd /Users/daisuketsukada/Documents/dsgarageUnity/arCam/arCamRN
npm run ios
```

### Android エミュレーターで起動

```bash
cd /Users/daisuketsukada/Documents/dsgarageUnity/arCam/arCamRN
npm start
# 別のターミナルで
npx react-native run-android
```

## トラブルシューティング

### ビルドエラーが発生した場合

1. **Pods を再インストール**
   ```bash
   cd ios
   rm -rf Pods Podfile.lock
   pod install
   ```

2. **Metro bundler のキャッシュをクリア**
   ```bash
   npm start -- --reset-cache
   ```

3. **node_modules を再インストール**
   ```bash
   rm -rf node_modules
   npm install
   ```

### Xcode でビルドエラー

- Xcode を一度完全に終了
- Derived Data を削除
  ```bash
  rm -rf ~/Library/Developer/Xcode/DerivedData
  ```
- `arCamRN.xcworkspace` を再度開く

## 次のステップ

### 1. アプリの動作確認

- [ ] iOS シミュレーターでアプリを起動
- [ ] Android エミュレーターでアプリを起動
- [ ] デバイスでの実機テスト

### 2. Unity as a Library の統合

- [ ] Unity プロジェクトを iOS 用にビルド
- [ ] Unity プロジェクトを Android 用にビルド
- [ ] React Native プロジェクトに Unity を統合
- [ ] Unity と React Native 間の通信を実装

## 関連リンク

- [React Native 公式ドキュメント](https://reactnative.dev/docs/getting-started)
- [Unity as a Library ドキュメント](https://docs.unity3d.com/Manual/UnityasaLibrary.html)
- [React Native New Architecture](https://reactnative.dev/docs/new-architecture-intro)
- [Hermes エンジン](https://hermesengine.dev/)

## 更新履歴

- 2025-11-24: 初版作成（React Native 0.82.1 環境セットアップ）

---

関連 Issue: #61
