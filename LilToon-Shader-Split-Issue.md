# lilToon シェーダースプリット問題

## 問題の概要

UniSILおよびRuntimeMaterialManagerでマテリアルを再構築する際、lilToonの**スプリットシェーダー（Hidden系）**が適用され、**公開用lilToonシェーダー**が使用されない問題が発生している。

---

## lilToonのシェーダー構造

lilToonは内部的に複数のシェーダーに分割されている：

| シェーダー名 | 用途 | GUID |
|-------------|------|------|
| `lilToon` | **公開用メインシェーダー** | `df12117ecd77c31469c224178886498e` |
| `Hidden/lilToonOutline` | 内部用（アウトライン付き） | `efa77a80ca0344749b4f19fdd5891cbe` |
| `Hidden/lilToonCutout` | 内部用（カットアウト） | - |
| `Hidden/lilToonTransparent` | 内部用（透過） | `3c79b10c7e0b2784aaa4c2f8dd17d55e` |
| `Hidden/lilToonTransparentOutline` | 内部用（透過+アウトライン） | - |
| その他多数... | | |

### lilToonの動作原理

1. **エディタ上**: ユーザーは `lilToon` シェーダーを選択
2. **内部処理**: lilToonはマテリアルのプロパティ（透過設定、アウトライン設定など）に基づいて、適切な`Hidden/*`シェーダーに自動的に切り替える
3. **保存時**: .matファイルには実際に使用されている`Hidden/*`シェーダーのGUIDが記録される

---

## 問題の詳細

### 症状

1. **ランタイムロード時**: `Shader.Find("lilToon")` が `Hidden/lilToonOutline` を返す場合がある
2. **マテリアル保存時**: 保存された.matファイルに `Hidden/*` シェーダーのGUIDが記録される
3. **再読み込み時**: エディタで開くと「シェーダーが見つからない」または正しく表示されない

### 発生箇所

**RuntimeMaterialManager.cs - GetLilToonShader()**
```csharp
private Shader GetLilToonShader()
{
    _fixedLilToonShader = Shader.Find("lilToon");
    // ↑ これが Hidden/lilToonOutline を返すことがある
}
```

**UniSIL - ShaderInferenceEngine**
- GUIDベースのシェーダー検索で `Hidden/*` シェーダーのGUIDを取得
- そのままマテリアルに適用

### 根本原因

1. **元の.matファイル**に `Hidden/*` シェーダーのGUIDが記録されている
2. **ShaderGuidDictionary**に `Hidden/*` シェーダーが登録されている
3. **UniSIL**のGUID検索が元のGUIDをそのまま使用する
4. `Shader.Find("lilToon")` の動作が不安定（`Hidden/*`を返す場合がある）

---

## 影響範囲

### 1. RuntimeMaterialManager
- `UseLilToonShaderOnly = true` でも `Hidden/*` が適用される可能性
- 保存されたマテリアルがエディタで正しく読み込めない

### 2. UniSIL
- GUID検索（Strategy 1）で `Hidden/*` シェーダーを取得
- 推論（Strategy 2）でも `Hidden/*` を推論結果として返す可能性
- `LilToonShaderNormalizer` が存在するが、正規化が不完全

### 3. マテリアル保存機能
- 保存された.matファイルに間違ったシェーダーGUIDが記録される

---

## 必要な対策

### 対策1: シェーダー取得方法の改善

**問題**: `Shader.Find("lilToon")` が不安定

**解決策**: パッケージパスから直接ロード
```csharp
// 推奨
Shader shader = AssetDatabase.LoadAssetAtPath<Shader>(
    "Packages/jp.lilxyzw.liltoon/Shader/lts.shader");

// フォールバック（ランタイム用）
if (shader == null)
    shader = Shader.Find("lilToon");
```

### 対策2: LilToonShaderNormalizer の強化

**現状**: `Hidden/lilToon*` → `lilToon` への正規化マッピングが存在

**改善点**:
1. 全ての `Hidden/lilToon*` バリアントをカバー
2. 正規化後のシェーダーが実際にロードできるか検証
3. ランタイムでも動作する実装

### 対策3: ShaderGuidDictionary の改善

**問題**: `Hidden/*` シェーダーが登録されており、GUID検索でヒットする

**解決策案**:
1. `Hidden/*` シェーダーを辞書から除外
2. または、`Hidden/*` を公開シェーダーにマッピングするテーブルを追加

### 対策4: マテリアル保存時のシェーダー置換

**実装済み（RuntimeMaterialManager）**:
```csharp
string lilToonShaderPath = "Packages/jp.lilxyzw.liltoon/Shader/lts.shader";
Shader correctLilToonShader = AssetDatabase.LoadAssetAtPath<Shader>(lilToonShaderPath);
materialCopy.shader = correctLilToonShader;
```

### 対策5: UniSIL側での対応

**必要な変更**:
1. `CreateMaterialFromMatFile()` でシェーダー取得後に正規化処理
2. `ShaderInferenceEngine` の推論結果を正規化
3. `Hidden/*` → 公開シェーダーのマッピングテーブルをUniSILに統合

---

## lilToon Hidden シェーダーの一覧（対応が必要）

```
Hidden/lilToonOutline
Hidden/lilToonCutout
Hidden/lilToonCutoutOutline
Hidden/lilToonTransparent
Hidden/lilToonTransparentOutline
Hidden/lilToonOnePassTransparent
Hidden/lilToonOnePassTransparentOutline
Hidden/lilToonTwoPassTransparent
Hidden/lilToonTwoPassTransparentOutline
Hidden/lilToonFur
Hidden/lilToonFurCutout
Hidden/lilToonFurTwoPass
Hidden/lilToonRefraction
Hidden/lilToonRefractionBlur
Hidden/lilToonGem
Hidden/lilToonFakeShadow
Hidden/lilToonLite
Hidden/lilToonLiteCutout
Hidden/lilToonLiteTransparent
Hidden/lilToonLiteOnePassTransparent
Hidden/lilToonLiteTwoPassTransparent
Hidden/lilToonLiteOutline
Hidden/lilToonLiteCutoutOutline
Hidden/lilToonLiteTransparentOutline
Hidden/lilToonLiteOnePassTransparentOutline
Hidden/lilToonLiteTwoPassTransparentOutline
Hidden/lilToonMulti
Hidden/lilToonMultiOutline
Hidden/lilToonMultiRefraction
Hidden/lilToonMultiFur
Hidden/lilToonMultiGem
```

---

## 推奨アクション

1. **短期**: RuntimeMaterialManagerでの保存時シェーダー置換（実装済み）
2. **中期**: UniSILに`Hidden/*`→公開シェーダーのマッピング機能を追加
3. **長期**: lilToonの内部構造に依存しない、よりロバストなシェーダー解決メカニズムの設計

---

## 関連リンク

- [Issue #51: FBXテクスチャ読み込み問題](https://github.com/dsgarage/PierCamera/issues/51)
- [Material Loading Error Handling Guide](./Material-Loading-Error-Handling)
- [lilToon GitHub](https://github.com/lilxyzw/lilToon)
