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

## 1.2.0

1.1.0の空、霧、水面の表現を保ちつつ、影マップとブルームの処理を軽くしました。Radeon 680Mでの実測では、1920×1080、描画距離10チャンクで平均137～173 FPSでした。計測対象は固定5場面と水辺を移動する区間です。
