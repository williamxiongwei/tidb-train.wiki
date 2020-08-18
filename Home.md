                           安装部署编译

1.安装Golang1.13

2.编译PD
git clone https://github.com/pingcap/pd
cd pd
make build

3.编译tiKV

curl -sSf https://static.rust-lang.org/rustup.sh | sh -s -- --channel=nightly
git clone https://github.com/pingcap/tikv
cd tikv
make release

4.编译tiDB
git clone https://github.com/pingcap/tidb.git $GOPATH/src/github.com/pingcap/tidb
cd $GOPATH/src/github.com/pingcap/tidb
make server

5.修改./store/tikv/txn.go
func newTiKVTxn(store *tikvStore) (*tikvTxn, error)   和  
func newTikvTxnWithStartTS(store *tikvStore, startTS uint64, replicaReadSeed uint32) (*tikvTxn, error)
分别添加
logutil.BgLogger().Info("hello transaction")

6.重新编译tiDB
7.启动服务
./pd-server \
  --name=pd1 \
  --data-dir=pd1 \
  --client-urls="http://127.0.0.1:2379" \
  --peer-urls="http://127.0.0.1:2380" \
  --initial-cluster="pd1=http://127.0.0.1:2380" \
  --log-file=pd1.log &
# start tikv, 3 instances
./tikv-server \
  --pd-endpoints="127.0.0.1:2379" \
  --addr="127.0.0.1:20160" \
  --data-dir=tikv1 \
  --log-file=tikv1.log &
./tikv-server \
  --pd-endpoints="127.0.0.1:2379" \
  --addr="127.0.0.1:20161" \
  --data-dir=tikv2 \
  --log-file=tikv2.log &
./tikv-server \
  --pd-endpoints="127.0.0.1:2379" \
  --addr="127.0.0.1:20162" \
  --data-dir=tikv3 \
  --log-file=tikv3.log &

./tidb-server \
  --store=tikv \
  --path="127.0.0.1:2379" \
  --log-file=tidb1.log &

8.测试

tail -f tidb1.log 发现，每一秒出现两次 hello transaction
