<!--
OpenStackにコンテナの実行環境をネットワークごとデプロイする
======================
//-->
<!--
[OpenStack Advent Calendar](http://www.adventar.org/calendars/569) 20 分です。
//-->

 > [OpenStack Advent Calendar 2015 ](http://www.adventar.org/calendars/968) 12/22 分です。


Heatのテンプレートを使ってあらかじめアップロード済みのコンテナ用のイメージをインスタンスを起動し、必要なL2/L3ネットワークを構成、相互に接続します。コンテナのインスタンスを外部からアクセスさせるためのNAT（Floating IP）とセキュリティグループを適用します。コンテナを使用することでインスタンスの構成がより開発者にとって使いやすいものとなるはずです。


参考) Heat Orchestration Template (HOT) Guide
http://docs.openstack.org/developer/heat/template_guide/hot_guide.html


### Heatテンプレートの概要
Heatはテンプレートファイルを使ってスタックと呼ばれるリソースの集合体を起動します。テンプレートは環境に合わせてカスタマイズ可能な形式で記述可能です。まとめると下記のような仕組みです。

- テンプレートから起動したものをStackと呼びます。これはイメージに対するインスタンスと考えればわかりやすいでしょう
- テンプレートのフォーマットとしては、JSONとYAMLフォーマットがあります。OpenStackユーザにとってはYAMLの方がおなじみで、可読性が高いといえますね
- AWS CloudFormationテンプレートのサポート - Heatのサービス上でCloudFormationのJSONをYAMLに変換します

今回は、Nova、Neutronでコンテナを動作させる環境を構成します。参考にしたYAML(photon-sample)は[こちら]です(https://github.com/nvpnathan/heat/blob/master/photon-sample.yaml)

プロバイダネットワークのUUIDをパラメータとして指定します
```yaml
parameters:

  external_network_id:
    type: string
    label: ext-net
    description: UUID of a Neutron external network
    default: fdb92e61-75e4-47ef-9b74-557af5b6147d
```

コンテナのイメージのパラメータ、ここでは実際にイメージに指定するGlanceイメージ名とFlavorを指定しています。

```yaml
  container_image:
    type: string
    description: Name of image to use for servers
    default: photon

  container_name:
    type: string
    description: Name of Docker Hub container to use
    default: vmwarecna/nginx

  flavor:
    type: string
    label: Flavor
    description: Type of instance (flavor) to be used on the compute instance.
    default: m1.small
```

上記のパラメータはコンテナのデプロイ時のパラメータとして利用します。イメージはあらかじめGlanceに他の環境で仮想マシン化したものをOVF形式でエクスポートしておき、そのイメージ名をパラメータとして指定します。


デプロイするコンテナ
---------------
### コンテナイメージ ###
今回コンテナ用に使うイメージのOSはPhoton OSです。ミニマルなLinuxコンテナホストです。ブート時のHeatテンプレートに対応させるためビルド済みのPhoton OS Tech Preview2 のcloud-initに少し手を加えています。
ソースコードは[こちら](https://github.com/vmware/photon)

<!--
[こちら（前回）](/mizumoto-da/openstack/wiki/OpenStack-Congress-Install---DevStack)のWikiページに簡単な示した手順でCongressを含めたOpenStack環境が構成されました。今回はポリシーサービスを利用するためのPythonベースのCongressクライアントのインストールを行い、コマンドのいくつかを実行します。  
 //-->

 
Dockerサービスの起動方法
------

### イメージのDockerサービスの起動 ###
Photon OSにはコンテナにあらかじめ必要なパッケージがインストール済みです。必要なdockerサービスを起動します。手動で行う場合は、systemdでdockerサービスを起動します。
```

$ sudo systemctl enable docker
$ sudo systemctl start docker
```



 

ベースイメージの構成は基本これで終わりです。他に必要なパッケージがあればyumまたはtdnf（dnfの軽量版実装）で追加します。

<!--
　HeatVIFのバインディングを
//-->


### コンテナのネットワークリソースのテンプレート

Heatテンプレートのリソースとしてネットワークをテンプレートとして指定します。具体的には、コンテナインスタンス用のネットワーク（OS::Neutron::Net）とサブネット（OS::Neutron::Subnet）にNeutronで行う定義を加えます。

```yaml
resources:
  # Create the web logical switch and configure DHCP.
  container_net0:
    type: OS::Neutron::Net
    properties:
      admin_state_up: true
      name: container-net0
  container_subnet_0:
    type: OS::Neutron::Subnet
    properties:
      name: container-subnet0
      cidr: 192.168.41.0/24
      dns_nameservers: [192.168.64.60]
      enable_dhcp: true
      gateway_ip: 192.168.41.1
      network_id: { get_resource: container_net0 }
```

ルータを作成し、ゲートウェイとしてプロバイダネットワークのUUID、コンテナサブネットを割り当てます。

```yaml
  # Create the router, add internal container interface, and add router uplink
  app_router_01:
    type: OS::Neutron::Router
    properties:
      admin_state_up: true
      name: app-router-01
  app_router_01_gw:
    type: OS::Neutron::RouterGateway
    properties:
      network_id: {get_param: external_network_id}
      router_id: { get_resource: app_router_01 }
  app_router_int0:
    type: OS::Neutron::RouterInterface
    properties:
      router_id: { get_resource: app_router_01 }
      subnet_id: { get_resource: container_subnet_0 }
```

コンテナインスタンス上でWeb用のコンテナを起動するので、不要なトラフィックが通過しないようにコンテナ用のセキュリティグループを構成します。
```yaml
  # Create the containers security group
  container_security_group:
    type: OS::Neutron::SecurityGroup
    properties:
      description: Allow web and SSH traffic from anywhere
      name: container-security-group
      rules:
        - remote_ip_prefix: 0.0.0.0/0
          protocol: tcp
          port_range_min: 80
          port_range_max: 80
        - remote_ip_prefix: 0.0.0.0/0
          protocol: tcp
          port_range_min: 22
          port_range_max: 22
```

インスタンス用のポートをコンテナネットワーク上に作成し、さらにセキュリティグループを割り当てます。
```yaml
  # Create port(s) on container logical network.
  container0_port0:
    type: OS::Neutron::Port
    properties:
      admin_state_up: true
      network_id: { get_resource: container_net0 }
      security_groups:
        - { get_resource: container_security_group }
```

さて、ようやくですがインスタンスのプロビジョニングを行います。その前に、コンテナの操作についてですが、通常リプジトリから入手したnginx Dockerイメージを起動するには下記のコマンドを使用してインスタンスのポート80で起動します。サンプルのWebコンテンツを返します。
```
docker run -d -p 80:80 vmwarecna/nginx
```

dockerの操作を自動化しますが、ここではコンテナインスタンス起動時のテンプレートのパラメータとして上記のコマンドを挿入します。

```yaml
  # Provision instance
  container0:
    type: OS::Nova::Server
    properties:
      name: Photon-Container0
      image: { get_param: container_image }
      flavor: { get_param: flavor }
      networks:
        - port: { get_resource: container0_port0 }
      user_data_format: RAW
      user_data:
        str_replace:
          params:
            __container__: { get_param: container_name }
          template: |
            #!/bin/bash
            set -ux
            docker pull __container__
            docker run -d -p 80:80 __container__
```

ここでは、NeutronのL2/L3ネットワークで外部へプロバイダネットワーク経由で接続するため、Floating IPの割り当てを行います。

```yaml
  # Attach floating IP
  container0_floating_ip:
    type: OS::Neutron::FloatingIP
    properties:
      floating_network_id: { get_param: external_network_id }
      port_id: { get_resource: container0_port0 }
outputs:
  container0_public_ip:
    description: Floating IP address of Container0 on the public network
    value: { get_attr: [ container0_floating_ip, floating_ip_address ] }
```

この環境で動作させているインスタンスには、Heatテンプレートで指定したセキュリティグループを適用して、DBのインスタンスは通常のUbuntuのイメージを使用してデプロイ後にパッケージをインストールしています。これがちゃんと認識されているようですね。

場合によっては単一のDocker Machineだけでなく複数ホストを含むようなコンテナ管理システムも必要になると思います。界隈ではdocker networkingへの機能追加やネットワークプラグインなどの動向、またコンテナ管理フレームワークMagnumが活発になっています。例えばKubenetesのクラスタを構成するには、Magnumを利用したセットアップが考えられます（が、またの機会にできればと）。いずれの場合もHeatを使ってNeutronネットワークを操作し、インスタンス内のコンテナのVIFやNeutronポートをうまくバインドし、オンデマンドでリソース間を接続するようになるはずです。
    