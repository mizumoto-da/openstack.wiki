ここでは、CongressのDevStackベースのインストール手順を示します。こちらのページを参考に実行しました。
https://github.com/stackforge/congress/blob/master/README.rst


Congress含むOpenStack環境のインストール
----------------
まず、最新のDevstackをgit cloneします。

```
$ git clone https://git.openstack.org/openstack-dev/devstack
```

次にcongress対応用のスクリプトをダウンロードし、先ほどのdevstackに変更を行います。

```
$ wget http://git.openstack.org/cgit/stackforge/congress/plain/contrib/devstack/prepare_devstack.sh

$ chmod u+x prepare_devstack.sh

$ ./prepare_devstack.sh
```

localrcのENABLED_SERVICES に congress を追加してDevStackを実行します。

```
ENABLED_SERVICES=congress,g-api,g-reg,key,n-api,n-crt,n-obj,n-cpu,n-sch,n-cauth,horizon,mysql,rabbit,sysstat,cinder,c-api,c-vol,c-sch,n-cond,quantum,q-svc,q-agt,q-dhcp,q-l3,q-meta,q-lbaas,n-novnc,n-xvnc,q-lbaas,ceilometer-acompute,ceilometer-acentral,ceilometer-anotification,ceilometer-collector,ceilometer-alarm-evaluator,ceilometer-alarm-notifier,ceilometer-api,s-proxy,s-object,s-container,s-account
```


```
/opt/devstack$ ./stack.sh 
++ trueorfalse False
+++ set +o
+++ grep xtrace
++ local 'xtrace=set -o xtrace'
++ set +o xtrace
+ OFFLINE=False
++ trueorfalse False
-- snip --
++ source /opt/devstack/lib/congress
+++ CONGRESS_DIR=/opt/stack/congress
+++ CONGRESSCLIENT_DIR=/opt/stack/python-congressclient
+++ CONGRESS_AUTH_CACHE_DIR=/var/cache/congress
+++ CONGRESS_HORIZON_DIR=/opt/stack/congress/contrib/horizon
+++ [[ -d /opt/stack/congress/bin/congress-server ]]
++++ get_python_exec_prefix
++++ is_fedora
++++ [[ -z Ubuntu ]]
++++ '[' Ubuntu = Fedora ']'
++++ '[' Ubuntu = 'Red Hat' ']'
++++ '[' Ubuntu = CentOS ']'
++++ '[' Ubuntu = OracleServer ']'
++++ is_suse
++++ [[ -z Ubuntu ]]
++++ '[' Ubuntu = openSUSE ']'
++++ '[' Ubuntu = 'SUSE LINUX' ']'
++++ echo /usr/local/bin
+++ CONGRESS_BIN_DIR=/usr/local/bin
+++ CONGRESS_CONF_DIR=/etc/congress
+++ CONGRESS_CONF=/etc/congress/congress.conf
+++ CONGRESS_PORT=1789
+++ CONGRESS_HOST=10.127.1.16
+++ CONGRESS_ADMIN_USERNAME=congress
+++ CONGRESS_AUTH_STRATEGY=keystone
+++ CONGRESS_DB_NAME=congress
-- snip --
Horizon is now available at http://10.127.1.16/
Keystone is serving at http://10.127.1.16:5000/v2.0/
Examples on using novaclient command line is in exercise.sh
The default users are: admin and demo
The password: password
This is your host ip: 10.127.1.16
2014-12-09 07:06:18.701 | stack.sh completed in 1085 seconds.
```

Policyメニューの表示とCongress
------------
DashboardにログインするとPolicyメニューが追加されています。[次回はCongressのクライアントの利用手順](https://github.com/mizumoto-da/openstack/wiki/OpenStack-Congress)を示します。

[![](https://github.com/mizumoto-da/openstack/wiki/images/congress-dashboards.png)](https://github.com/mizumoto-da/openstack/wiki/images/congress-dashboard.png) 

[![](https://github.com/mizumoto-da/openstack/wiki/images/vmware-nsx-bookS.jpg)](http://www.amazon.co.jp/dp/4844337114)   