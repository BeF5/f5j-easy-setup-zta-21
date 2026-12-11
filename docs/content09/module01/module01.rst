IPsec VPNへの設定変更
======================================

既存のConnectivity Profileに設定されているSSL-VPNの設定をIPsecに変更します。

Connectivity Profile内の「VPN Profile type」を「SSL」から「IPsec」に変更することで、SSL-VPNからIPsecに変換できます。

.. note::
   既存の接続プロファイルをIPsecからSSL-VPNに変換することはサポートされておらず、新しいプロファイルを作成する必要があります。


事前設定
--------------------------------------

- VPEの設定を以下のように、4-1でWizardで設定した際の状態に戻してください。

.. figure:: images/mod9-1-1.png
   :scale: 100%
   :align: center
   


- またWindows 11に入れたクライアント証明書も削除してください。


SSL-VPNからIPsec VPNへの変更
--------------------------------------

Wizardで設定したSSL-VPNの設定をIPsecに変更いたします。Windows EdgeクライアントまたはmacOS版F5 Accessを使用することで、クライアントはBIG-IPへのIPsecトンネルを確立し、バックエンドネットワークに安全にアクセスできます。

- Wizardで作成したConnectivity Profileを変更します。

.. figure:: images/mod9-1-2-1.png
   :scale: 50%
   :align: center


- VPN Profile Typeを「SSL」から「IPsec」に変更します。

.. figure:: images/mod9-1-2-2.png
   :scale: 100%
   :align: center




マシン証明書認証の設定
--------------------------------------

接続端末のシステム領域に格納されたマシン証明書と秘密鍵を検証し、正規端末の認証およびIPsecトンネルとのセッション紐付けを行う設定です。 VPE（Visual Policy Editor）のアクセスポリシー上に Machine Cert Auth エージェントを配置し、検査対象の証明書ストアと検証用の Certificate Authority Profile を指定します。

Certificate Authority Profileの設定
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

マシン証明書を発行した認証局(CA)を信頼先として定義し、APMが証明書の署名検証や失効確認を行うための基準となるプロファイル設定です。 事前にインポートしたCA証明書を Local Traffic > Profiles > SSL > Certificate Authority で割り当てて作成し、VPEの Machine Cert Auth エージェントに紐付けます。

- Certificate Authority Profileを作成します。

.. figure:: images/mod9-1-3-1-1.png
   :scale: 40%
   :align: center


- Certificate Authority Profile内の「Trusted Certificate Authority」にマシン証明書を署名したCA証明書を指定します。

.. figure:: images/mod9-1-3-1-2.png
   :scale: 40%
   :align: center




マシン証明書認証の設定
^^^^^^^^^^^^^^^^^^^^^

VPEでマシン証明書認証の設定をします。

- Access ProfileのVPEを変更します。IPsec VPNに必要な「Machine Cert Auth」を追加します。

.. figure:: images/mod9-1-3-2-1.png
   :scale: 100%
   :align: center


- 以下のように「Macine Cert Auth」を追加します。

.. figure:: images/mod9-1-3-2-2.png
   :scale: 100%
   :align: center
   

- 追加した「Machine Cert Auth」の設定を変更します。

.. figure:: images/mod9-1-3-2-3.png
   :scale: 100%
   :align: center


   - 「CA Profile」に先程設定したCertificate Authority Profileを指定します。

.. figure:: images/mod9-1-3-2-4.png
   :scale: 100%
   :align: center
   

- 設定を適用します。

.. figure:: images/mod9-1-3-2-5.png
   :scale: 100%
   :align: center


Access IPsec Policiesの証明書変更
--------------------------------------

IKEv2トンネル確立時には Client SSL Profile ではなく本ポリシーの証明書が提示されるため、初期値(default)のままだとクライアントOS側で自己署名証明書による検証エラーとなり接続が拒否されます。 正規のVPN接続先であることをクライアントOSに証明するため、信頼されたCAが発行し接続先名のSANおよびサーバー認証属性を持つサーバ証明書・秘密鍵へ変更します。

- 「Network > Access IPsec > Access IPsec Policies」から自動生成されているポリシーがあることを確認して、クリックしてください。

.. figure:: images/mod9-1-4-1.png
   :scale: 50%
   :align: center

- 「IKE Phase-1 Configuration」内の「Certificate」と「Key」を以前設定したサーバ証明書とキーに設定変更してください。

.. figure:: images/mod9-1-4-2.png
   :scale: 100%
   :align: center


