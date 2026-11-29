# LitLink — Mac用の仮想オーディオケーブル：すべてのアプリに音量・EQ・ルーティングを

LitLinkは、macOS用の無料の仮想オーディオドライバー兼アプリ別音量ミキサーです。Macの音声とマイクを、Discord、OBS、Zoom、QuickTime、DAWなど、どのアプリにも送れます。スイッチ1つで設定でき、Audio MIDI設定は不要です。Proでは、最大31バンドのイコライザー、アプリごとのルーティング、複数の機器での同時再生が加わります。

**[LitLinkを無料でダウンロード](https://github.com/linguaholic/litlink-app/releases/latest)** · [日本語のサイト](https://litpads.app/ja/litlink) · [LitLink Proを購入](https://litpads.app/ja/litlink/buy) · [English README](README.md)

macOS 14以降 · Apple SiliconとIntel · 約10.2 MB · Appleの公証済み

> このLitLinkはMac用のオーディオアプリです。リンクまとめサービスの「lit.link（リットリンク）」とは関係ありません。アプリの表示は現在英語のため、ボタン名はLitLinkでの表示のまま記載しています。

## LitLinkとは？

LitLinkは、**LitLink Audio Bridge**という仮想オーディオデバイスをMacに追加します。どのアプリからでも入力として選べ、Macの音声、マイク、またはその両方を受け取れます。BlackHoleなどの仮想オーディオケーブルと違い、Audio MIDI設定で機器を組み立てる必要はなく、スイッチ1つですべて設定されます。さらに、macOSにはなかったアプリ別の音量ミキサーも使えます。

## LitLink Free（無料、アカウント不要、期間制限なし）

- **アプリごとの音量：** アプリごとのスライダーとミュートを、アプリ画面とメニューバーで操作できます。
- **System Audio Passthrough：** Macの音を聞きながら、すべての音声をLitLink Audio Bridgeに送ります。
- **Mic Passthrough：** マイク（USB、内蔵、オーディオインターフェイス、AirPodsなどのBluetoothヘッドセット）の音声を重ねます。
- **録音：** システム音声、マイク、またはその両方をWAVファイルに録音します。
- **メニューバー、設定ガイド、** 再起動後も残る設定。

## LitLink Pro（買い切り29米ドル、または月額3.99米ドル。7日間の無料体験つき）

- **イコライザー：** 3・10・31バンドまたはパラメトリック、35種類のプリセット。アプリ単位、トラック単位、またはMac全体の音に使え、リミッターつきです。
- **最大400%の音量：** 音の小さいアプリを大きくできます。
- **アプリごとのルーティング：** 各アプリを8つのLitLinkトラックのいずれか、または別の出力機器に送れます。
- **複数の出力を同時に：** スピーカー、ヘッドホン、テレビを同期させて同時に鳴らせます。
- **Mix ModeとHear yourself：** 配信・録音・通話用のミックスを作り、自分の声や楽器をごくわずかな遅延で聞けます。
- **マルチトラック録音とエディター、** 2本目のマイクや楽器、Audio Unitエフェクト、OBS・Discord・DAW用の好きなトラック名。

1つのライセンスで最大2台のMacに使えます。

## 5つのステップで開始

1. [LitLinkのインストーラー](https://github.com/linguaholic/litlink-app/releases/latest)をダウンロードして開きます。
2. 「アプリケーション」フォルダからLitLinkを起動します。
3. **System Audio Passthrough**をオンにします。
4. Discord、OBS、Zoomなどのアプリで、入力に**LitLink Audio Bridge**を選びます。
5. 必要に応じて**Mic Passthrough**をオンにすると、自分の声も送れます。

## よくある質問

**WindowsのようなMac用の音量ミキサーはありますか？**  
macOSの音量は1つだけです。LitLinkを使うと、音を出しているアプリごとにスライダーとミュートボタンが無料で使えます。詳しくは[Macでアプリごとに音量を調整する方法](https://litpads.app/ja/litlink/per-app-volume-control-mac)をご覧ください。

**LitLinkはSoundSourceの代わりになりますか？**  
はい。アプリごとの音量とミュートはLitLinkでは無料です。Pro（買い切り29米ドル）では、EQ、最大400%の音量、Audio Unitエフェクト、アプリごとの出力先が加わります。SoundSourceは49米ドルです。LitLinkのEQは、ヘッドホンでもスピーカーでも使えます。お使いのヘッドホンの機種に合わせた補正プロファイル（Headphone EQ）やMagic Boostが必要な場合は、SoundSourceをお選びください。

**LitLinkはBlackHoleやLoopbackの代わりになりますか？**  
はい。Macの音声とマイクをほかのアプリに送れます（無料）。アプリを個別のトラックや出力に送ることもできます（Pro）。最大64チャンネルのデバイスが必要な場合はLoopback（99米ドル）、アプリなしのオープンソースのドライバーだけが欲しい場合はBlackHoleをお選びください。詳しくは[Mac用の仮想オーディオケーブル](https://litpads.app/ja/litlink/virtual-audio-cable-mac)をご覧ください。

**LitLinkにはMac用のイコライザーがありますか？**  
はい、Proにあります。3・10・31バンドまたはパラメトリックで、35種類のプリセットつきです。無料版には含まれませんが、カードの登録なしで7日間試せます。詳しくは[Mac用イコライザー](https://litpads.app/ja/litlink/mac-equalizer)をご覧ください。

**Macの内部音声を録音するには？**  
System Audio Passthroughをオンにして、Recordをクリックします。Macで再生される音がすべてWAVファイルに録音されます。無料で、時間制限はありません。

**LitLinkは安全ですか？**  
LitLinkはDeveloper ID証明書で署名され、Appleの公証を受けています。ドライバーはカーネル拡張ではなく、macOSのオーディオサービス内で動くCore Audioプラグインです。

**LitLinkをアンインストールするには？**  
LitLinkのサイドバー下部にある**Uninstall Driver**をクリックしてから、「アプリケーション」フォルダのLitLinkを削除します。

## Support

サポートは英語またはドイツ語で対応しています： [support@litpads.app](mailto:support@litpads.app)
