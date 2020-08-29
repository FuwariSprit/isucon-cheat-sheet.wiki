## pprofの導入
importに以下を追記
```
"net/http"
_ "net/http/pprof"
```
main()に以下を追記
```
go func() {
    log.Println(http.ListenAndServe("localhost:6060", nil))
}()
```

## go-torchの導入
[go-torch](https://github.com/uber-archive/go-torch)
$GOPATH/bin にパスが通っているか確認する。通っていなければ以下  
`export PATH=$PATH:/home/isucon/go/bin`

go-torchを追加
`$ go get github.com/uber/go-torch`

flamegraphを表示するやつを追加
```
$ cd /usr/local/bin
$ sudo wget https://raw.githubusercontent.com/brendangregg/FlameGraph/master/flamegraph.pl
$ sudo chmod +x flamegraph.pl
```

## 実行
`$ go-torch --url http://localhost:6060/debug/pprof/profile -p > torch.svg`
