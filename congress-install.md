Congress クライアントの利用とポリシーサービス
======================
こちらのページに示した手順でCongressを含めたOpenStack環境が構成されました。今回はポリシーサービスを利用するためのPythonベースのCongressクライアントのインストールを行い、コマンドの幾つかを実行します。  
 

 
使い方
------
### クライアントのインストール ###

```
sudo apt-get install python-pip
  
sudo pip install python-congressclient
```
  
インストールはこれで終わりです。実際にはCongressクライアントも含んだpython-openstackclientがインストールされたことになります。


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



    function f () {
        alert(0);  /* 先頭に4文字のスペース、
                      もしくはタブを挿入します */
    }
 
パラメータの解説
----------------
リストの間に空行を挟むと、それぞれのリストに `<p>` タグが挿入され、行間が
広くなります。
 
    def MyFunction(param1, param2, ...)
 
+   `param1` :
    _パラメータ1_ の説明
 
+   `param2` :
    _パラメータ2_ の説明
 
関連情報
--------
### リンク、ネストしたリスト
1. [リンク1](http://example.com/ "リンクのタイトル")
    * ![画像1](http://github.com/unicorn.png "画像のタイトル")
2. [リンク2][link]
    - [![画像2][image]](https://github.com/)
 
  [link]: http://example.com/ "インデックス型のリンク"
  [image]: http://github.com/github.png "インデックス型の画像"
 
### 引用、ネストした引用
> これは引用です。
>
> > スペースを挟んで `>` を重ねると、引用の中で引用ができますが、
> > GitHubの場合、1行前に空の引用が無いと、正しくマークアップされません。
 
ライセンス
----------
Copyright &copy; 2011 xxxxxx
Licensed under the [Apache License, Version 2.0][Apache]
Distributed under the [MIT License][mit].
Dual licensed under the [MIT license][MIT] and [GPL license][GPL].
 
[Apache]: http://www.apache.org/licenses/LICENSE-2.0
[MIT]: http://www.opensource.org/licenses/mit-license.php
[GPL]: http://www.gnu.org/licenses/gpl.html