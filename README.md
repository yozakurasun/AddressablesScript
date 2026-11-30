# AddressablesDataManager（Addressables アセット管理クラス）

Unity の Addressables によるアセットのロード・リリースを、アドレスを指定するだけで扱えるようにした管理クラスです。

| 項目 | 内容 |
| --- | --- |
| 制作環境 | Unity / C#（Addressables、UniTask） |
| 制作期間 | 21日 |
| 担当 | 個人制作（設計・実装すべて本人） |

## 制作のきっかけ

CSV などのアセットを常にメモリに残しておくのではなく、必要なときに読み込んで不要になったら解放するために Addressables を導入しました。
ただし Addressables では、解放時に読み込み時のハンドルを渡す必要があり、読み込む側が毎回ハンドルを保持しなければならず扱いにくい状態でした。
ほかのメンバーも使うことを想定し、Manager 側でアドレスとハンドルを保持して、アドレスの指定だけで読み込み・解放できる設計にしました。

## 主な機能

| 関数 | 内容 |
| --- | --- |
| `GetAssetByAddress<T>(address)` | アドレス指定でロード。ロード済みなら参照カウントを増やして返す |
| `GetAssetsByLabel<T>(label)` | ラベル指定で一括ロード |
| `Release(address)` | 参照カウントを減らし、0 になったらメモリから解放 |
| `ReleaseByLabel(label)` | ラベル指定で一括リリース |
| `ReleaseAll()` | 全アセットを強制リリース |
| `ReleaseMemory()` | 未使用アセットをメモリから解放（フェード時などに呼び出し） |

- ロード・リリースのログは、エディター実行時のみ出力されます（`Conditional("UNITY_EDITOR")`）。

## 使用例

```csharp
var data = await AddressablesDataManager.GetAssetByAddress<TextAsset>("StageData");
// ...使用後
AddressablesDataManager.Release("StageData");
```

## 作者

保坂 雅樹（yozakurasun）
- GitHub：https://github.com/yozakurasun
- ポートフォリオ：https://2450dg0013.weebly.com/
