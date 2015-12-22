Havanaというと最終リリースの2014.2.4も含めてもうすでに今年の9月でEOL(End of Life - https://wiki.openstack.org/wiki/Releases )を迎えてしまっています。つい1年ちょっと前にGrizzlyやFolsomを触っていたかと思うと月日の経つのは早い、特にオープンソースのコミュニティの時間の速度はあっという間だなと思います。実際のシステムを導入したり運用する上ではコミュニティのペースにサイクルを合わせて考える必要を強く感じますね。

> _[OpenStack Advent Calendar（2枚目）](http://www.adventar.org/calendars/602) 2014/12/19 分です（[12/10分はこちら](https://github.com/mizumoto-da/openstack/wiki/OpenStack-Congress)）。_


このあいだのParis SummitでNeutronのJunoの前後含めここ2年ほどの変化についての興味深いセッションがありましたのでここで紹介したいと思います。


***

### Can you trust Neutron?
_A tour of scalability and reliability improvements from Havana to Juno Salvatore Orlando (@taturiello) Aaron Rosen (@aaronorosen)_

https://www.openstack.org/summit/openstack-paris-summit-2014/session-videos/presentation/can-you-trust-neutron-a-tour-of-scalability-and-reliability-improvements-from-havana-to-juno
***

HavanaからJunoへの変化を見るために、テスト用のシングル構成のOpenStack環境を準備して、インスタンスのブート時の条件を変えてL2エージェントの性能を測定するという方法を取っています。この約1年間に1672回のコミットと、147,765行の追加（と70127行の削除）がなされていますので、その結果スケーラビリティと信頼性がどうなったか数値化してみたということですね。

具体的には同時に1〜20サーバを作成して、L2エージェント処理の待ち時間、インタフェースが統合ブリッジに接続するまでの時間と、インタフェースがUpになりVIFがnovaにアタッチされpingの疎通が図れるまでの時間などでインスタンスとポートという観点で確認しています。同じタイミングで起動したり動作させることでコンポーネントのどこに問題が出るかがわかる、というのがポイントです。

### スケーラビリティの測定指標と結果

**インスタンス（インスタンス作成時点を開始時間）**
- t_active - インスタンスがactive状態に到達するまで
- t_ping - インスタンスがpingに疎通するまで
- t_allocate_net - インスタンス用のネットワークが設定されるまで

**ポート（VIFがplugged状態になった時点を開始時間）**
- t_up - ポートが接続されるまで
- t_dhcp - ポート用にDHCPが追加されるまで

例えばDHCPエージェントはdnsmasqの設定に合わせて配信を行うという動作になっていますが、インスタンスように新しいインタフェースが追加されるタイミングで、新しいエントリがdnsmasqのリース情報ファイルに書き込まれるまでの時間や、DHCPリースを行ってpingが通過するまでの時間が含まれることになります。

下記以降のグラフでは赤がHavana、青がJunoを示しています。

* _t_upの違い_
[![](https://github.com/mizumoto-da/openstack/wiki/images/neutron-ctn-t_up.png)](http://www.slideshare.net/salv_orlando/can-you-trust-neutron)  

Havana、Junoでは10インスタンス/ポートぐらいまでは問題無いですが、より集約度をあげてそれ以上に増加すると割合的により高い負荷が伸びていってしまってます。100VMを起動するような場合にはえらいことになりそうですね。これに対してJunoではまっすぐに比例する直線的な傾向を示しています。t_allocate_netについてもJunoでかなり安定感が増しています（元の[スライド](http://www.slideshare.net/salv_orlando/can-you-trust-neutron)または[セッション](https://www.openstack.org/summit/openstack-paris-summit-2014/session-videos/presentation/can-you-trust-neutron-a-tour-of-scalability-and-reliability-improvements-from-havana-to-juno)を参照ください）。


また、信頼性に関してはML2がHavanaに追加された時点ではDBロックの問題があった(https://bugs.launchpad.net/neutron/+bug/1283522 DB lock timeout errors with parallel operations)ためで、特定のリクエスト条件でこれが発生してしまいます。


    2014-02-21 16:30:01.884 12480 TRACE neutron.openstack.common.rpc.amqp OperationalError: (OperationalError) 
    (1205, 'Lock wait timeout exceeded; try restarting transaction') 
    'UPDATE ipavailabilityranges SET first_ip=%s WHERE ipavailabilityranges.allocation_pool_id = %s AND ipavailabilityranges.first_ip = %s AND ipavailabilityranges.last_ip = %s' ('10.100.0.3', '78167ef8-03ff-4808-8e5f-fabe7f8b44d9', '10.100.0.2', '10.100.0.14')

原因はこれだけではないですが、実はHavana以前ではインスタンスのブート失敗率が結構高かったという結果が如実に表れてます。

* _インスタンスのブート失敗率 - スケーラビリティと信頼性の一例を示す結果_
[![](https://github.com/mizumoto-da/openstack/wiki/images/neutron-ctn-vmfailure.png)](http://www.slideshare.net/salv_orlando/can-you-trust-neutron)  

Junoがリリースされた今となっては、裏を返して信頼性が高まったといえるでしょうか。


### NovaとNeutronのステータスと情報の更新通知
これ以外にもnovaでインスタンスをブートするときにネットワークが接続される前に次のシーケンスに移ってインスタンスがアクティブになってしまう、という問題がありました。そうするとインスタンスのDHCPクライアントが再取得を行わず外部ネットワークからインスタンスに接続ができないケースがでてきてしまいます。NovaとNeutron間のイベントレポーティングに問題があったことを挙げています。これはオペレーションステータスを示すバックエンドの仕組みがなかったということがあります。



これに対してNeutronのバックエンドからポートがアクティブかどうかのステータスを元にインスタンスのVIFがネットワークに接続されたことをnovaに通知し、比較すると非常に良くなったということですね。インスタンスがアクティブになる=ネットワークも接続可能となりました。関連パラメータはnova.conf 内の vif_plugging_timeout、vif_plugging_is_fatal のパラメータで調整できます。

こうした理由で、t_activeとt_pingについてはHavanaとJuno間でほとんど差がない（改善もあるだろうが処理が追加されたため少し遅くなっている）傾向にあるようです。
[![](https://github.com/mizumoto-da/openstack/wiki/images/neutron-ctn-t_active_ping.png)](http://www.slideshare.net/salv_orlando/can-you-trust-neutron)  

同じようにFloating IPについてもL3エージェントに通知して有効化した時にサーバに通知を返すと言った仕組みが組み込まれました。
確かに経験上インスタンスにFloating IPを割り当ててもNova上の情報がアップデートされていないケースはよくあった気がします。Up/Downのステータスが適切に管理されるようになりました。ovs−monitorも定期的な動作から変更を検知して処理を行うようにしたりといった改善もあります。


### 今後のNeutronのスケーラビリティと信頼性の改善

運用上はハイパーバイザー間のネットワークやプラグインに特定の問題、さらには管理や運用も絡んでくるので個別のコンポーネントや主要コンポーネント間のやりとりひとつとっても課題は尽きないですね。
これ以外にもREST APIやメッセージキューのワーカーを複数化したり、IPAMモジュールのIPアドレスのリサイクル化を進めたりトランザクション中の不要なロッククエリを取り除いたりといったエンハンスも行われていきます。

興味深い内容としては、L2 OVSエージェントは定期的に統合ブリッジに接続したVIFの情報を取得するのですが、現在のライブラリはovs-vsctlなどのovsコマンドを利用する形式になっています。外部にコントローラや一元的な管理機構を搭載したようなハイエンドのNeutronプラグインではOVSDBのチャネルを利用して外部から直接スイッチのOVSDBを操作する方法が一般的です。

これに少し近い形でローカルのOVSエージェントがOVSDBを直接取得するように改善(おそらく https://blueprints.launchpad.net/neutron/+spec/vsctl-to-ovsdb )されていくことになりそうです。

Neutronが扱うインスタンスのNICは信頼性向上のためにはモニタリングと冗長性の仕組みが改善されていく必要がありますので、スケーラブルな監視が搭載されていくのは望ましい方向性ですね。例えばML2プラグインでもOVSDBにpollingしながらネットワーク情報を取得していくようになればOpenStack全体の安定性に貢献できそうです。


### まとめ

ネットワークが有効にならなければインスタンスもほぼ利用できないわけでNovaからみるとこれまで色々とやり玉に挙がることも多かったNeutronがらみの処理の遅延や失敗などの問題について、解消されるケースが増えてきたと思います。ML2ではプラグインそのものの動作と各ドライバーやエージェントの連係動作が複雑化する傾向にあるので、こうした点も含めて注意が必要ですね。

Folsomはまだ動力としてはペダルを漕いでいる状態だったが、Grizzlyでエンジンを、Havanaで３輪の自動車、Icehouse徐々に車として走り出せるようになってきて、Junoはトヨタカムリぐらいの信頼性（スピードとか見た目のカッコよさを追求しなければ）というぐらいに到達した、ということですね。

* _Analysing progress_
[![](https://github.com/mizumoto-da/openstack/wiki/images/neutron-ctn-progress.png)](http://www.slideshare.net/salv_orlando/can-you-trust-neutron)  


****

#### PR
そんなSalvatoreとAaronにも大いに協力してもらった、OpenStack Neutronの詳細とその歴史は[こちら](https://github.com/mizumoto-da/openstack/wiki#neutron)の6章が詳しいです。

    
    