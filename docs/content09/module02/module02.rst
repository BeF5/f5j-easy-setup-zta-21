Windows11へのマシン証明書認証の設定とリモートアクセス
======================================

IPsec VPNに変更するにあたりマシン証明書証明書をクライアントにインストールします。

.. note::
   マニュアルからの抜粋：
   https://techdocs.f5.com/en-us/edge-client-7-2-7/big-ip-access-policy-manager-edge-client-and-application-configuration-7-2-7/access-ipsec.html
   IPsec authentication supports only machine certificate authentication, requiring the machine certificate agent to be configured within the access policy. Without the configured machine certificate agent, IPsec will fail to establish a connection. For more information, refer to BIG-IP Zero Trust Access: Visual Policy Editor.


マシン証明書のインストール
--------------------------------------

.. note::
   本手順書ではマシン証明書のWindows11へのインストール手順は完了しております。


Windows11で `Win + R` キーを押し、 `certlm.msc` と入力して Enter を押します。

.. figure:: images/mod9-2-1-1.png
   :scale: 70%
   :align: center


「証明書 - ローカルコンピュータ > 個人 > 証明書」に「PC001.abc-company.com」の証明書が入っていることを確認してください。

.. figure:: images/mod9-2-1-2.png
   :scale: 40%
   :align: center


Windows11からリモートアクセス
--------------------------------------

- Chromeを使い、https://www.abc-company.comにアクセスします。アクセスするとマシン証明書を検証するかの表示が出ますので、「検査の開始」を押します。

.. figure:: images/mod9-2-2-1.png
   :scale: 80%
   :align: center
   

- 「F5 Endpoint Inspectorを開く」を押します。

.. figure:: images/mod9-2-2-2.png
   :scale: 80%
   :align: center
   

- ユーザー名/パスワード入力後、VPN開始のポップアップが表示されますので「Start」をクリックします。

.. figure:: images/mod9-2-2-3.png
   :scale: 80%
   :align: center
   

- 「F5 VPNを開く」をクリックします。

.. figure:: images/mod9-2-2-4.png
   :scale: 80%
   :align: center
   
- 接続されると以下の状態になり、プロトコルも「IPsec/IKEv2」になっていることがわかります。

.. figure:: images/mod9-2-2-5.png
   :scale: 80%
   :align: center
   

- IPsecが繋がっている状態で、Chromeのブックマークバーにある「PEOLD WEB Server 1」と「PEOLD WEB Server 2」をクリックすると、アクセスできることがわかります。

.. figure:: images/mod9-2-2-6.png
   :scale: 80%
   :align: center
   
