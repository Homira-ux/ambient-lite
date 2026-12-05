# Ambient Lite

Minecraft Java Edition 1.21.1向けのIrisシェーダーパックです。オーバーワールドに柔らかい影、時間帯に応じた空と霧、水面の反射を加えます。

## ダウンロード

[Ambient Lite 1.2.0 ZIP](./Ambient-Lite-1.2.0.zip?raw=true)

ZIPのSHA-256

`CCC759E285C851D85D52D8A398A9A8E099D16E8216951A4EE693999E0886E64F`

## 導入

1. Minecraft Java Edition 1.21.1に対応するIrisとSodiumを導入します。Fabric Loader 0.16.14、Iris 1.8.8、Sodium 0.6.13で動作を確認しました。
2. ダウンロードしたZIPを展開せず、Minecraftインスタンスの `shaderpacks` に置きます。
3. ビデオ設定のシェーダーパック画面で **Ambient-Lite-1.2.0.zip** を選択します。

### Prism Launcherの既存インスタンスに追加する

1. ゲームを終了し、Prism Launcherで対象のインスタンスを右クリックします。**編集 → バージョン**を開き、Minecraftが **1.21.1** であることと、使用中のModローダーを確認します。バニラのインスタンスには、同じ画面からFabricまたはNeoForgeを追加できます。
2. 下の表から、使用中のローダーに合うIrisとSodiumのJARをダウンロードします。**編集 → Mod → ファイルを追加（Add File）**でインスタンスに追加します。IrisとSodiumがすでに導入されている場合は、対応する組み合わせを確認し、各Modを1つずつ有効にします。

   | 既存のModローダー | Iris | Sodium |
   | --- | --- | --- |
   | Fabric | [1.8.8](https://modrinth.com/mod/iris/version/zsoi0dso) | [0.6.13](https://modrinth.com/mod/sodium/version/u1OEbNKx) |
   | NeoForge | [1.8.12](https://modrinth.com/mod/iris/version/t3ruzodq) | [0.6.13](https://modrinth.com/mod/sodium/version/Pb3OXVqC) |

3. 同じインスタンスの**編集 → シェーダーパック（Shader Packs）→ ファイルを追加（Add File）**で、[Ambient Lite 1.2.0 ZIP](./Ambient-Lite-1.2.0.zip?raw=true)を展開せずに追加します。インスタンスのゲームフォルダー内にある `shaderpacks` にZIPを直接コピーしても追加できます。
4. 対象インスタンスを起動し、Minecraftの**設定 → ビデオ設定 → シェーダーパック**で `Ambient-Lite-1.2.0.zip` を選択して適用します。ゲーム内にシェーダーパック画面が出ない場合は、同じインスタンスの**編集 → Mod**でIrisとSodiumが有効か確認します。

## 1.2.0

1.1.0の空、霧、水面の表現を保ちつつ、影マップとブルームの処理を軽くしました。Radeon 680Mでの実測では、1920×1080、描画距離10チャンクで平均137～173 FPSでした。計測対象は固定5場面と水辺を移動する区間です。
