# Ambient Lite

Minecraft Java Edition 1.21.1・26.4向けのIrisシェーダーパックです。オーバーワールドに柔らかい影、時間帯に応じた空と霧、水面の反射を加えます。

## ダウンロード

### 1.2.1-mc26.4（Minecraft 26.4専用）

[26.4専用版ZIP](https://github.com/Homira-ux/ambient-lite/releases/download/v1.2.1-mc26.4/Ambient-Lite-1.2.1-mc26.4.zip) · [変更点と1080pの実測](https://github.com/Homira-ux/ambient-lite/releases/tag/v1.2.1-mc26.4)

### 1.2.0（Minecraft 1.21.1・26.4）

[Ambient Lite 1.2.0 ZIP](./Ambient-Lite-1.2.0.zip?raw=true)

ZIPのSHA-256

`CCC759E285C851D85D52D8A398A9A8E099D16E8216951A4EE693999E0886E64F`

## 導入

1. 使用するMinecraftとModローダーに対応したIrisとSodiumを導入します。動作確認済みの組み合わせは、下の表を参照してください。
2. ダウンロードしたZIPを展開せず、Minecraftインスタンスの `shaderpacks` に置きます。
3. ビデオ設定のシェーダーパック画面で、追加したAmbient LiteのZIPを選択します。

### Prism Launcherで26.4のインスタンスを新規作成する

1. Prism Launcherの **起動構成を追加（Add Instance）** を開き、**カスタム（Custom）** でMinecraft **26.4** と **Fabric** を選んで作成します。動作確認に使用したFabric Loaderは **0.20.1** です。
2. 作成したインスタンスを右クリックし、**編集 → 設定 → Java** で **Java 25** を選びます。Prism LauncherのJava自動管理を使う場合は、ランチャーの **設定 → Java** でJavaバージョンの自動検出とMojang Javaの自動ダウンロードを有効にします。 [Prism Launcher公式のJava設定ガイド](https://prismlauncher.org/wiki/getting-started/installing-java/)
3. 作成したインスタンスの **編集 → Mod → ファイルを追加（Add File）** で、Minecraft 26.4用のFabric版IrisとSodiumのJARを追加します。 [Iris 1.12.4](https://modrinth.com/mod/iris/version/ZPKMScvh) · [Sodium 0.9.4](https://modrinth.com/mod/sodium/version/Q5eO2uNw)
4. 同じインスタンスの **編集 → シェーダーパック（Shader Packs）→ ファイルを追加（Add File）** で、26.4専用版のZIPを展開せずに追加します。 [26.4専用版ZIP](https://github.com/Homira-ux/ambient-lite/releases/download/v1.2.1-mc26.4/Ambient-Lite-1.2.1-mc26.4.zip)
5. インスタンスを起動し、Minecraftの **設定 → ビデオ設定 → シェーダーパック** で、追加したAmbient LiteのZIPを選択して適用します。

Windowsで起動時に画面が表示されない場合は、このページの「Minecraft 26.4のWindowsで画面が表示されない場合」にある設定を確認してください。

### Prism Launcherの既存インスタンスに追加する

1. ゲームを終了し、Prism Launcherで対象のインスタンスを右クリックします。**編集 → バージョン**を開き、Minecraftのバージョンと使用中のModローダーを確認します。バニラのインスタンスには、同じ画面から下の表に対応するModローダーを追加できます。
2. 下の表から、MinecraftとModローダーに合うIrisとSodiumのJARをダウンロードします。**編集 → Mod → ファイルを追加（Add File）**でインスタンスに追加します。IrisとSodiumがすでに導入されている場合は、対応する組み合わせを確認し、各Modを1つずつ有効にします。

   | Minecraft Java | Java | 既存のModローダー | Iris | Sodium |
   | --- | --- | --- | --- | --- |
   | 26.4 | 25 | Fabric Loader 0.20.1 | [1.12.4](https://modrinth.com/mod/iris/version/ZPKMScvh) | [0.9.4](https://modrinth.com/mod/sodium/version/Q5eO2uNw) |
   | 1.21.1 | 21 | Fabric Loader 0.16.14 | [1.8.8](https://modrinth.com/mod/iris/version/zsoi0dso) | [0.6.13](https://modrinth.com/mod/sodium/version/u1OEbNKx) |
   | 1.21.1 | 21 | NeoForge 21.1.251 | [1.8.12](https://modrinth.com/mod/iris/version/t3ruzodq) | [0.6.13](https://modrinth.com/mod/sodium/version/Pb3OXVqC) |

3. 同じインスタンスの**編集 → シェーダーパック（Shader Packs）→ ファイルを追加（Add File）**で、ダウンロード欄から使用するMinecraftに対応したZIPを選び、展開せずに追加します。インスタンスのゲームフォルダー内にある `shaderpacks` にZIPを直接コピーしても追加できます。
4. 対象インスタンスを起動し、Minecraftの**設定 → ビデオ設定 → シェーダーパック**で、追加したAmbient LiteのZIPを選択して適用します。ゲーム内にシェーダーパック画面が出ない場合は、同じインスタンスの**編集 → Mod**でIrisとSodiumが有効か確認します。

### Minecraft 26.4のWindowsで画面が表示されない場合

このPCでは、Vulkan・DXGI表示・VSyncを有効にした構成で動作を確認しました。タイトル画面が表示されない場合は、Minecraftを終了してから、Prism Launcherで対象インスタンスのゲームフォルダーにある `options.txt` の該当行を次の値に変更し、起動し直します。項目がない場合は追記します。

```text
preferredGraphicsBackend:"vulkan"
preferDXGIPresent:true
enableVsync:true
```

## 1.2.1-mc26.4

影マップを1024、影の描画距離を96ブロックとし、影を滑らかにする参照を1画素あたり4回に減らしました。Radeon 680Mでの1080p実測では、水辺を移動したときの平均FPSが87.9から107.1に上がり、P99フレーム時間は19.93 msから12.12 msに改善しました。 [全場面の比較と測定条件](https://github.com/Homira-ux/ambient-lite/releases/tag/v1.2.1-mc26.4)

## 1.2.0

1.1.0の空、霧、水面の表現を保ちつつ、影マップとブルームの処理を軽くしました。Minecraft 1.21.1の実測では、Radeon 680M、1920×1080、描画距離10チャンクで平均137～173 FPSでした。計測対象は固定5場面と水辺を移動する区間です。
