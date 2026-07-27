Zero Trust Accessネットワークアクセス動作概要
======================================

Zero Trust Accessのネットワークアクセスは、以下のような流れで動作します。


.. figure:: images/mod1-1.png
   :scale: 70%
   :align: center


1. クライアントがWebブラウザにURL: https://vpn.xyz.comを入力。
2. クライアントPCはvpn.xyz.comのIPアドレスを解決するために、DNSクエリを送信。
3. DNSサーバからvpn.xyz.comのIPアドレスを得る。
4. Webブラウザは、そのIPアドレス (バーチャルサーバ)宛にHTTPSリクエストを送信。
5. BIG-IP Zero Trust Accessは、ログインページを表示。
6. クライアントは、ユーザ名とパスワードを入力。
7. BIG-IP Zero Trust Accessは認証サーバに問合せを行い、認証が正しく行われたことのレスポンスを得る。
8. BIG-IP Zero Trust AccessはクライアントPCとの間でSSL-VPNトンネルを確立する。このとき、クライアントPCのPPPアダプタには事前にZero Trust Accessに設定されたIPアドレスプールの中から一つIPアドレスが払い出される。(この後クライアントPCは、PPPアダプタを使ってオフィスサーバ群へアクセスができるようになる。)
9. PPPアダプタから出たIPパケットは、インターネット上のグローバルIPアドレスでカプセル化 (=トンネル化)されBIG-IP Zero Trust Accessに到着。Zero Trust Accessはそのカプセル化を解き、Zero Trust Accessのルーティングテーブルに従ってそのカプセル化が解かれたIPパケットを送り出す。
