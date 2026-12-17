# Ambient Lite

Minecraft Java Edition 1.21.1・26.4向けのIrisシェーダーパックです。オーバーワールドに柔らかい影、時間帯に応じた空と霧、水面の反射を加えます。

## ダウンロード

ワールドを開いて **F3** を押し、デバッグ画面の描画API（`OpenGL` または `Vulkan`）とMinecraftのバージョンを確認して、下の表からZIPを選んでください。Minecraft 26.4では、既定の描画APIがVulkanです。 [Minecraft 26.4公式ノート](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-4)

| Minecraft Java | 描画API | 選ぶZIP | 確認状況 |
| --- | --- | --- | --- |
| 1.21.1 | OpenGL | [1.2.0 ZIP][zip-120] | 動作確認・1080p計測済み |
| 26.3 | OpenGL | [1.2.0 ZIP][zip-120]を試す | 動作・性能とも未検証 |
| 26.3 | Vulkan | 動作確認済みのZIPなし | 26.3で試す場合は、OpenGLと1.2.0の組み合わせを推奨 |
| 26.4 | Vulkan | [1.2.1-mc26.4 ZIP][zip-121-mc264] | Windows・DXGIオンで動作確認・1080p計測済み |
| 26.4 | OpenGL | [1.2.0 ZIP][zip-120]を試す | 検証に使ったWindows PCでは黒画面になり、動作未確認 |

26.4のVulkanでは1.2.0も動作確認済みです。1080pでフレーム時間のばらつきを抑えたい場合は、26.4専用の1.2.1-mc26.4を選んでください。 [変更点と1080pの実測](https://github.com/Homira-ux/ambient-lite/releases/tag/v1.2.1-mc26.4)

1.2.0 ZIPのSHA-256

`CCC759E285C851D85D52D8A398A9A8E099D16E8216951A4EE693999E0886E64F`

[zip-120]: ./Ambient-Lite-1.2.0.zip?raw=true
[zip-121-mc264]: https://github.com/Homira-ux/ambient-lite/releases/download/v1.2.1-mc26.4/Ambient-Lite-1.2.1-mc26.4.zip

## 導入

1. 使用するMinecraftとModローダーに対応したIrisとSodiumを導入します。動作確認済みの組み合わせは、下の表を参照してください。
2. [ダウンロード](#ダウンロード)欄でMinecraftのバージョンと描画APIに合うZIPを選び、展開せずにインスタンスの `shaderpacks` に置きます。
3. ビデオ設定のシェーダーパック画面で、追加したAmbient LiteのZIPを選択します。

### Prism Launcherで26.4のインスタンスを新規作成する

1. Prism Launcherの **起動構成を追加（Add Instance）** を開き、**カスタム（Custom）** でMinecraft **26.4** と **Fabric** を選んで作成します。動作確認に使用したFabric Loaderは **0.20.1** です。
2. 作成したインスタンスを右クリックし、**編集 → 設定 → Java** で **Java 25** を選びます。Prism LauncherのJava自動管理を使う場合は、ランチャーの **設定 → Java** でJavaバージョンの自動検出とMojang Javaの自動ダウンロードを有効にします。 [Prism Launcher公式のJava設定ガイド](https://prismlauncher.org/wiki/getting-started/installing-java/)
3. 作成したインスタンスの **編集 → Mod → ファイルを追加（Add File）** で、Minecraft 26.4用のFabric版IrisとSodiumのJARを追加します。 [Iris 1.12.4](https://modrinth.com/mod/iris/version/ZPKMScvh) · [Sodium 0.9.4](https://modrinth.com/mod/sodium/version/Q5eO2uNw)
4. インスタンスを起動し、ワールド内で **F3** を押して描画APIを確認します。ゲームを終了し、[ダウンロード](#ダウンロード)欄の26.4の行から、表示された描画APIに合うZIPを選びます。
5. インスタンスの **編集 → シェーダーパック（Shader Packs）→ ファイルを追加（Add File）** で、選んだZIPを展開せずに追加します。
6. インスタンスを起動し、Minecraftの **設定 → ビデオ設定 → シェーダーパック** で、追加したAmbient LiteのZIPを選択して適用します。

Windowsで起動時に画面が表示されない場合は、このページの「Minecraft 26.4のWindowsで画面が表示されない場合」にある設定を確認してください。

### Prism Launcherの既存インスタンスに追加する

1. ゲームを終了し、Prism Launcherで対象のインスタンスを右クリックします。**編集 → バージョン**を開き、Minecraftのバージョンと使用中のModローダーを確認します。バニラのインスタンスには、同じ画面から下の表に対応するModローダーを追加できます。
2. 下の表から、MinecraftとModローダーに合うIrisとSodiumのJARをダウンロードします。**編集 → Mod → ファイルを追加（Add File）**でインスタンスに追加します。IrisとSodiumがすでに導入されている場合は、対応する組み合わせを確認し、各Modを1つずつ有効にします。

   | Minecraft Java | Java | 既存のModローダー | Iris | Sodium |
   | --- | --- | --- | --- | --- |
   | 26.4 | 25 | Fabric Loader 0.20.1 | [1.12.4](https://modrinth.com/mod/iris/version/ZPKMScvh) | [0.9.4](https://modrinth.com/mod/sodium/version/Q5eO2uNw) |
   | 1.21.1 | 21 | Fabric Loader 0.16.14 | [1.8.8](https://modrinth.com/mod/iris/version/zsoi0dso) | [0.6.13](https://modrinth.com/mod/sodium/version/u1OEbNKx) |
   | 1.21.1 | 21 | NeoForge 21.1.251 | [1.8.12](https://modrinth.com/mod/iris/version/t3ruzodq) | [0.6.13](https://modrinth.com/mod/sodium/version/Pb3OXVqC) |

   26.3など、表にないMinecraftバージョンで試す場合は、使用中のMinecraftとModローダーに対応するIrisとSodiumを選んでください。

3. 対象インスタンスを起動し、ワールド内で **F3** を押して描画APIを確認します。[ダウンロード](#ダウンロード)欄でMinecraftのバージョンと描画APIに合うZIPを選びます。
4. ゲームを終了し、同じインスタンスの **編集 → シェーダーパック（Shader Packs）→ ファイルを追加（Add File）** で、選んだZIPを展開せずに追加します。インスタンスのゲームフォルダー内にある `shaderpacks` にZIPを直接コピーしても追加できます。
5. 対象インスタンスを起動し、Minecraftの **設定 → ビデオ設定 → シェーダーパック** で、追加したAmbient LiteのZIPを選択して適用します。ゲーム内にシェーダーパック画面が出ない場合は、同じインスタンスの **編集 → Mod** でIrisとSodiumが有効か確認します。

### Minecraft 26.4のWindowsで画面が表示されない場合

DXGIはWindowsでの画面表示に使うオプションで、既定はオフです。検証に使ったPCでは、Vulkan・DXGI表示・VSyncを有効にすると画面を表示できました。タイトル画面が表示されない場合は、Minecraftを終了してから、Prism Launcherで対象インスタンスのゲームフォルダーにある `options.txt` の該当行を次の値に変更し、起動し直します。項目がない場合は追記します。起動後にF3でVulkanと表示されていれば、ダウンロード欄のVulkan向けZIPを選びます。

```text
preferredGraphicsBackend:"vulkan"
preferDXGIPresent:true
enableVsync:true
```

## 1.2.1-mc26.4

影マップを1024、影の描画距離を96ブロックとし、影を滑らかにする参照を1画素あたり4回に減らしました。Radeon 680Mでの1080p実測では、水辺を移動したときの平均FPSが87.9から107.1に上がり、P99フレーム時間は19.93 msから12.12 msに改善しました。 [全場面の比較と測定条件](https://github.com/Homira-ux/ambient-lite/releases/tag/v1.2.1-mc26.4)

## 1.2.0

1.1.0の空、霧、水面の表現を保ちつつ、影マップとブルームの処理を軽くしました。Minecraft 1.21.1の実測では、Radeon 680M、1920×1080、描画距離10チャンクで平均137～173 FPSでした。計測対象は固定5場面と水辺を移動する区間です。
