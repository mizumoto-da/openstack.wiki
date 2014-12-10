python congressclientとポリシーサービス
======================

> [OpenStack Advent Calendar](http://www.adventar.org/calendars/569) 2014/12/10 分です。

Congress クライアントの利用とポリシーサービス
---------------
[こちら（前回）](/mizumoto-da/openstack/wiki/OpenStack-Congress-Install---DevStack)のページに示した手順でCongressを含めたOpenStack環境が構成されました。今回はポリシーサービスを利用するためのPythonベースのCongressクライアントのインストールを行い、コマンドのいくつかを実行します。  
 

 
Congressの使い方
------
### クライアントのインストール ###

```
$ sudo apt-get install python-pip
  
$ sudo pip install python-congressclient
```
  
インストールは基本これで終わりです。実際にはCongressクライアントも含んだpython-openstackclientがインストールされたことになります。認証情報とともに実行できます。


### データソースの確認 ###
ポリシー定義の元となるデータソースは、各OpenStackのコンポーネントに対応したドライバにより抽象化されアクセスできるようになっています。データソースの一覧を確認します。

```
$ openstack congress datasource list
+------------+----------+---------+------+--------+
| id         | owner_id | enabled | type | config |
+------------+----------+---------+------+--------+
| ceilometer | d6cage   | True    | None | None   |
| glancev2   | d6cage   | True    | None | None   |
| nova       | d6cage   | True    | None | None   |
| keystone   | d6cage   | True    | None | None   |
| cinder     | d6cage   | True    | None | None   |
| swift      | d6cage   | True    | None | None   |
| neutron    | d6cage   | True    | None | None   |
+------------+----------+---------+------+--------+
```

ここでは、OpenStackの代表的なデータソースとしてNovaやNeutron、KeyStoneがCongressのデータソースとして統合化されていることが確認されます。これはCongressプロジェクトのさまざまなコントリビュータにより実現されています。上記以外のデータソースについてもドライバを開発、追加すれば対応できることになります。[プロジェクトのページ](https://github.com/stackforge/congress/blob/master/doc/source/cloudservices.rst#5-writing-a-datasource-driver)にドライバの記述方法が公開されていますので、今後もさまざまなソースが増えていきそうですね。

python-congressclientとCongressデータソース
-------
Congressクライアントで対応可能なコマンドは以下の通りです(出力は簡略化)。

```
$ openstack --help
Command-line interface to the OpenStack APIs

Commands:

  congress datasource list  List Datasources.
  congress datasource row list  List datasource rows.
  congress datasource schema show  Show schema for datasource.
  congress datasource status list  List status for datasource.
  congress datasource table list  List datasource tables.
  congress datasource table schema show  Show schema for datasource table.
  congress policy list  List Policy.
  congress policy row list  List policy rows.
  congress policy rule create  Create a policy rule.
  congress policy rule delete  Delete a policy rule.
  congress policy rule list  List policy rules.
  congress policy rule show  Show a policy rule.
  congress policy simulate  Show the result of simulation.
  congress policy table list  List policy tables.
```

例えばNovaのデータソース テーブルを表示してみます。

```
$ openstack congress datasource table list nova
+--------------+
| id           |
+--------------+
| flavors      |
| floating_IPs |
| servers      |
+--------------+
```

また、Novaのserversテーブルを表示しています。

```
$ openstack congress datasource row list nova servers
+--------------------------------------+-----------------------------------------------+----------------------------------------------------------+--------+----------------------------------+----------------------------------+--------------------------------------+-----------+
| id                                   | name                                          | host_id                                                  | status | tenant_id                        | user_id                          | image_id                             | flavor_id |
+--------------------------------------+-----------------------------------------------+----------------------------------------------------------+--------+----------------------------------+----------------------------------+--------------------------------------+-----------+
| 2746b889-54f1-42a6-ad60-764f139a55b6 | congress-2746b889-54f1-42a6-ad60-764f139a55b6 | 60806722982a68c5da0cd946c4d3899602ad4254e4362a603b5c53e7 | ACTIVE | 02229ad12d3a42e5abc7daa7cf994097 | 46b89421e355406d84b91589026e266d | 11931c03-b6c7-41d1-b55f-00903c37a1b3 | 1         |
| 246ae239-cdb7-46c8-be1a-1e4f152f6c7b | congress-246ae239-cdb7-46c8-be1a-1e4f152f6c7b | 60806722982a68c5da0cd946c4d3899602ad4254e4362a603b5c53e7 | ACTIVE | 02229ad12d3a42e5abc7daa7cf994097 | 46b89421e355406d84b91589026e266d | 11931c03-b6c7-41d1-b55f-00903c37a1b3 | 1         |
| a974ee7a-aea1-4adb-89eb-68e2a69aca72 | congress-a974ee7a-aea1-4adb-89eb-68e2a69aca72 | 60806722982a68c5da0cd946c4d3899602ad4254e4362a603b5c53e7 | ACTIVE | 02229ad12d3a42e5abc7daa7cf994097 | 46b89421e355406d84b91589026e266d | 11931c03-b6c7-41d1-b55f-00903c37a1b3 | 1         |
+--------------------------------------+-----------------------------------------------+----------------------------------------------------------+--------+----------------------------------+----------------------------------+--------------------------------------+-----------+
```

Neutronのデータソースでセキュリティグループのrawリストを表示してみます。

```
$ openstack congress datasource row list neutron security_groups
+----------------------------------+---------+------------------------+--------------------------------------+
| tenant_id                        | name    | description            | id                                   |
+----------------------------------+---------+------------------------+--------------------------------------+
| b748c4fa0a3a4703b37c32aa73784ec0 | default | Default security group | 5f059389-c95d-4028-9ed7-1296b8a3d3ee |
| c6605a5dbb9546c7b8f2581d97d269b2 | default | Default security group | b0ac4d73-c6f0-4d88-b507-27a32ab683b2 |
| b748c4fa0a3a4703b37c32aa73784ec0 | secure  |                        | 7bd2c6e6-6e4c-4d7c-b66c-fff7ecfa3183 |
| 02229ad12d3a42e5abc7daa7cf994097 | default | Default security group | ba695877-5266-44dd-b270-42a89eb49ea9 |
| 91147e867b7c474e98f865821670d2cf | default | Default security group | bdb69a5a-d822-41e9-8510-8569551666ed |
| 02229ad12d3a42e5abc7daa7cf994097 | secure  |                        | 7af5f588-01e8-471c-9f1f-654314a8192d |
+----------------------------------+---------+------------------------+--------------------------------------+
```

この環境で動作させているインスタンスには、デフォルトのセキュリティグループと、別途定義した「secure」セキュリティグループが設定されているものと混在して存在しています。これがちゃんと認識されているようですね。このほか、ポートのリストなどもデータソースとして利用できます。


次回はこうしたデータソースを用いてポリシー定義を行ってみようと思っています。

[![](https://github.com/mizumoto-da/openstack/wiki/images/congress-dashboard-policydetails.png)](https://github.com/mizumoto-da/openstack/wiki/images/congress-dashboard-policydetail.png)

    
    
    
***
    
    
    
    
ところで、OpenStackの専門書といってもよい書籍が最近発売されました。[こちら](https://github.com/mizumoto-da/openstack/wiki/Home#neutron)にも書きましたがOpenStackやNeutronについてかなり詳しく書いてますので、最新のネットワーク技術やクラウドアーキテクチャを詳しく知りたい方は是非ご一読ください。    
    
* [詳解VMware NSX ネットワーク仮想化の基礎と応用](http://www.amazon.co.jp/dp/4844337114)     

[![詳解VMware NSX ネットワーク仮想化の基礎と応用](https://github.com/mizumoto-da/openstack/wiki/images/vmware-nsx-bookss.jpg)](http://www.amazon.co.jp/dp/4844337114)       

[http://www.amazon.co.jp/dp/4844337114](http://www.amazon.co.jp/dp/4844337114)
