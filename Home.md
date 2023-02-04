# pksv_autoについて
ポケモンSVの色々な作業を自動化するためのスクリプト類。
JoycontrolPluginを使う前提となっています。
(NXBTは色々触った結果イマイチだったのでこちらで)


# 導入
JoycontrolPluginをインストールし、Switchとペアリングできる状態にしておく
以下のサイトなどを参考にするとよい。
https://qiita.com/almtr/items/38a7f0c3056024532e8d

上記記事ではWindowsから仮想マシンを経由してSwitchを操作しているが、
Windows側でもBluetooth機器を使いたい場合には別のマシン(Raspiなど)を用意した方がよい。
本リポジトリの作者はRaspberry Pi 4 B+で動作確認している。


# 各スクリプトの使い方
- [seri.py(競りでのオシャボ厳選自動化)](https://github.com/dj-kata/pksv_auto/wiki/seri.py%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)