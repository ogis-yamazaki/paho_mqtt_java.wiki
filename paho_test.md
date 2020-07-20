
## pahoのテスト実行

**（proxy下でテストをすると、一部のテストが失敗します。）**

コンソールを用意し、まずbroker(mosquitto)を立ち上げる。

```
./start-broker.sh
```

次のように複数ポートで起動する。
```
INFO 20200720 104355 Starting TCP listener on address '' port 1883 
INFO 20200720 104355 Starting TCP listener on address '' port 18883 
INFO 20200720 104355 Starting TCP listener on address '' port 18884 with TLS support
INFO 20200720 104355 Starting TCP listener on address '' port 18885 with TLS support
INFO 20200720 104355 Starting TCP listener on address '' port 18886 with TLS support
INFO 20200720 104355 Starting TCP listener on address '' port 18887 with TLS support
INFO 20200720 104355 Starting TCP listener on address '' port 18888 
```


そして、別のコンソールを開き、テストディレクトリに移動し、mavenでテストを起動する


```
cd org.eclipse.paho.client.mqttv3.test
mvn test
```