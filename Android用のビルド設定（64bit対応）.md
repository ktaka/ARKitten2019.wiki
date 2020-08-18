[Google Play開発者サービス(AR)](https://play.google.com/store/apps/details?id=com.google.ar.core&hl=ja)のバージョンが1.9に更新され、ARCoreのサイトでアナウンスされていた[「64bitデバイスでは32bitサポートは2020年8月に無くなります」](https://developers.google.com/ar/64bit)という条件が適用されています。

UnityのAndroid用のビルド設定を次のように変更することで64bit用のアプリをビルドすることができます。

1. UnityのFileメニューから［Build Settings...］を選択する
1. PlatformでAndroidが選択されていな場合はAndroidを選択して［Switch Platform］を押す
1. ［Player Settings］ボタンを押す
1. Player Settingsダイアログの［Other Settings］にある［Scripting Backend］をMonoからIL2CPPに変更する
1. それに伴い設定可能になるTarget ArchitecturesのARM64をONにする

これまで動いていたはずのARCoreを使ったAndroid用アプリが突然動かなくなったという方もいらっしゃるかと思います。連載の誌面ではご案内できておらずご迷惑をおかけしました。
