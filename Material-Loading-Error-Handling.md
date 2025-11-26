# Material Loading Error Handling Guide

このドキュメントは、FBXローダーにおけるマテリアル読み込みエラーのパターンと解決策をまとめたものです。

Issue #51 の調査・修正履歴に基づいています。

---

## 目次

1. [エラーパターン一覧](#エラーパターン一覧)
2. [パターン別詳細](#パターン別詳細)
3. [診断フローチャート](#診断フローチャート)
4. [ログの読み方](#ログの読み方)

---

## エラーパターン一覧

| # | パターン | 症状 | 修正コミット | ステータス |
|---|---------|------|-------------|-----------|
| 1 | パス構築の問題 | `[ERROR] Could not find extract root` | `953efc2` | ✅ 修正済 |
| 2 | シェーダー名が Unknown | MaterialManifestのシェーダー名が全て "Unknown" | `dbaa175` | ✅ 修正済 |
| 3 | ShaderGuidDictionary未ロード | `✗ ShaderGuidDictionary not available` | 手動生成 | ✅ 修正済 |
| 4 | .matファイルパスの誤り | `.mat files found` → `FAILED` | `bf8d859` | ✅ 修正済 |
| 5 | 複数マテリアル取得失敗 | 2つ以上のマテリアルで1つしか取得されない | `5955bf7` | ✅ 修正済 |
| 6 | テクスチャGUID不一致 | `Applied 0 textures` | `0bfa431` | ✅ 修正済 |
| 7 | テクスチャ名マッチング方向性 | Lace2 → Lace.png にマッチしない | `5ffbd7d` | ✅ 修正済 |
| 8 | マテリアル重複 | 同じマテリアルが複数回割り当て | `091f715` | ✅ 修正済 |
| 9 | メッシュ名とマテリアル名の不一致 | `FAILED: No material found` (多数) | - | ⚠️ 要対応 |

---

## パターン別詳細

### パターン1: パス構築の問題

**症状**
```
[ERROR] Could not find extract root (no Manifest found within 5 levels up from /Users/.../aiCam)
```

**原因**
`RuntimeMaterialManager.cs` Line 572 で `extractedPath` がファイルパスであることを前提としていた。
しかし、RuntimeAssimpFBXLoaderはディレクトリパスを渡していた。

```csharp
// 問題のコード
string fbxDir = Path.GetDirectoryName(extractedPath);
// extractedPath = "/Users/.../ExtractedUnityPackage" (ディレクトリ)
// 結果: "/Users/.../aiCam" (親ディレクトリ) ← 間違い
```

**修正** (`953efc2`)
```csharp
string fbxDir;
if (Directory.Exists(extractedPath))
{
    fbxDir = extractedPath;  // ディレクトリならそのまま使用
}
else if (File.Exists(extractedPath))
{
    fbxDir = Path.GetDirectoryName(extractedPath);  // ファイルなら親を取得
}
```

---

### パターン2: シェーダー名が Unknown

**症状**
```
[Manifest] Found: Cloth (shader: Unknown)
[Manifest] Found: Hair (shader: Unknown)
```

**原因**
`RuntimeMaterialManifestBuilder.cs:149` でシェーダー名を "Unknown" としてプレースホルダー設定。
`ResolveShaderNames()` が呼ばれていなかった。

**修正** (`dbaa175`)
`UnityPackageExtractor.cs` の `GenerateMaterialManifest()` でシェーダー名解決を追加:
```csharp
var shaderGuidDict = ShaderGuidDictionaryLoader.LoadDictionary();
if (shaderGuidDict != null)
{
    RuntimeMaterialManifestBuilder.ResolveShaderNames(manifest, shaderGuidDict);
    // 解決後のManifestを再保存
}
```

---

### パターン3: ShaderGuidDictionary未ロード

**症状**
```
[UniSIL] ✗ ShaderGuidDictionary not available
```

**原因**
`Assets/Resources/ShaderGuidDictionary.json` が存在しない。

**修正**
Unity Editor で `Tools/UniSIL/ShaderGuid Dictionary Builder` を実行して生成。

```bash
# 確認コマンド
ls -lh Assets/Resources/ShaderGuidDictionary.json
```

---

### パターン4: .matファイルパスの誤り

**症状**
```
[Manifest] Found material in manifest: Cloth
[Fallback] No .mat files found
✗ FAILED: No material found
```

**原因**
`RuntimeMaterialManager.cs` Line 648 で `entry.assetPath` を無視して独自にパスを構築:
```csharp
// 問題のコード
string matPath = Path.Combine(searchDir, searchName + ".mat");
// 結果: "/Users/.../ExtractedUnityPackage/Cloth.mat" ← 間違い
// 正解: "/Users/.../ExtractedUnityPackage/Assets/Kyoko/Materials/Cloth.mat"
```

**修正** (`bf8d859`)
```csharp
string matPath = entry.assetPath;  // Manifestに記録された正しいパスを使用
```

---

### パターン5: 複数マテリアル取得失敗

**症状**
```
Node: Body
searchNames: ["Body", "Alpha"]
Result: ["Body"] (1 material only)
```

**原因**
`SearchTexturesInParentDirectory()` で最初のマテリアル発見時に即座に `return`:
```csharp
// 問題のコード
foreach (var searchName in searchNames) {
    if (material != null) {
        materials.Add(material);
        return materials;  // ← 即座にreturn、残りを検索しない
    }
}
```

**修正** (`5955bf7`)
```csharp
foreach (var searchName in searchNames) {
    if (material != null) {
        materials.Add(material);
        // 次のsearchNameも検索続行
    }
}
// 全検索完了後にreturn
if (materials.Count > 0) return materials;
```

---

### パターン6: テクスチャGUID不一致

**症状**
```
[UniSIL] Material has 3 texture properties
Applied 0 textures
```

**原因**
UnityPackage解凍時に `.meta` ファイルが新しいGUIDで再生成される:
- `.mat` ファイル内のGUID: `d37338412eb0d5246b39ecda2694f2c2` (元のプロジェクト)
- `TextureManifest.json` のGUID: `0726400c0bad95f67a3db4fe5cfdd399` (解凍後)
- → GUIDベース検索が100%失敗

**修正** (`0bfa431`)
マテリアル名ベースのテクスチャ検索を実装:
```csharp
// GUIDではなくマテリアル名でテクスチャを検索
string materialBaseName = materialData.name;  // e.g., "Cloth"
foreach (var texEntry in textureManifest.textures) {
    string fileName = Path.GetFileNameWithoutExtension(texEntry.relativePath);
    if (fileName.Contains(materialBaseName)) {
        // テクスチャをロード
    }
}
```

---

### パターン7: テクスチャ名マッチング方向性

**症状**
```
Material: Lace2
Texture file: Lace.png
→ マッチしない
```

**原因**
`"Lace".Contains("Lace2")` → false（ファイル名がマテリアル名を含むかのみチェック）

**修正** (`5ffbd7d`)
双方向マッチングを実装:
```csharp
bool nameMatches =
    fileName.Contains(materialBaseName, StringComparison.OrdinalIgnoreCase) ||
    materialBaseName.Contains(fileName, StringComparison.OrdinalIgnoreCase);
```

---

### パターン8: マテリアル重複

**症状**
```
✓ SUCCESS: 3 material(s) applied
  - Body
  - Alpha
  - Body  ← 重複
```

**原因**
複数の `searchName` が同じマテリアルに解決される場合に重複チェックなし。

**修正** (`091f715`)
```csharp
bool isDuplicate = materials.Any(m => m.name == material.name);
if (!isDuplicate) {
    materials.Add(material);
} else {
    Debug.Log($"⚠ Duplicate material skipped: {material.name}");
    UnityEngine.Object.Destroy(material);  // メモリリーク防止
}
```

---

### パターン9: メッシュ名とマテリアル名の不一致

**症状**
```
--- Searching for: Body ---
✗ FAILED: No material found

--- Searching for: ブーツ ---
✗ FAILED: No material found
```

**原因**
メッシュ名とマテリアル名が異なる命名規則を使用:

| メッシュ名 | 期待されるマテリアル |
|-----------|---------------------|
| Body | 肌.mat |
| ブーツ | 服.mat |
| スカート | 服.mat |
| ジャケット | 服.mat |
| ブラ | 下着.mat |
| パンツ | 下着.mat |
| 髪(前髪) | 髪.mat |
| 髪(後ろ髪) | 髪.mat |

**修正方法（未実装）**
1. `MaterialCacheDatabase` の設定
2. メッシュ→マテリアルのマッピングテーブル作成
3. FBX内のマテリアル割り当て情報を参照

---

## 診断フローチャート

```
マテリアル読み込み失敗
        │
        ▼
┌─────────────────────────────────┐
│ ログに "Could not find extract │
│ root" があるか？                │
└─────────────────────────────────┘
        │ Yes → パターン1: パス構築問題
        │ No
        ▼
┌─────────────────────────────────┐
│ シェーダー名が "Unknown" か？   │
└─────────────────────────────────┘
        │ Yes → パターン2: シェーダー名未解決
        │ No
        ▼
┌─────────────────────────────────┐
│ "ShaderGuidDictionary not      │
│ available" があるか？           │
└─────────────────────────────────┘
        │ Yes → パターン3: Dictionary未生成
        │ No
        ▼
┌─────────────────────────────────┐
│ "Applied 0 textures" か？       │
└─────────────────────────────────┘
        │ Yes → パターン6/7: テクスチャ検索問題
        │ No
        ▼
┌─────────────────────────────────┐
│ マテリアルは見つかるが重複？    │
└─────────────────────────────────┘
        │ Yes → パターン8: 重複問題
        │ No
        ▼
┌─────────────────────────────────┐
│ "FAILED: No material found"    │
│ が多数出力される？              │
└─────────────────────────────────┘
        │ Yes → パターン9: 名前マッピング問題
```

---

## ログの読み方

### ログファイルの場所
```
aiCam/FBXImportLogs/
├── FBX_Import_YYYYMMDD_HHMMSS.txt      # メイン読み込みログ
├── MaterialManager_Log_*.txt            # マテリアル検索詳細
└── *.png                                # デバッグスクリーンショット
```

### 主要なログメッセージ

| メッセージ | 意味 |
|-----------|------|
| `✓ Loaded MaterialManifest: N materials` | Manifest読み込み成功 |
| `✓ Material reconstructed successfully` | マテリアル再構築成功 |
| `✓ Loaded texture by material name` | テクスチャ読み込み成功 |
| `✗ FAILED: No material found` | マテリアル検索失敗 |
| `⚠ Duplicate material skipped` | 重複マテリアルをスキップ |
| `Applied 0 textures` | テクスチャ適用失敗 |

### デバッグ用grep例
```bash
# 失敗パターンを抽出
grep -E "FAILED|ERROR|✗" FBX_Import_*.txt

# 成功パターンを確認
grep -E "SUCCESS|✓" MaterialManager_Log_*.txt

# テクスチャ適用状況
grep "Applied .* textures" MaterialManager_Log_*.txt
```

---

## 関連リンク

- [Issue #51: FBXテクスチャ読み込み問題](https://github.com/dsgarage/PierCamera/issues/51)
- [RuntimeMaterialManager.cs](../blob/main/aiCam/Assets/Scripts/FBXLoader/Materials/RuntimeMaterialManager.cs)
- [UnityPackageExtractor.cs](../blob/main/aiCam/Assets/Scripts/FBXLoader/UnityPackage/UnityPackageExtractor.cs)
