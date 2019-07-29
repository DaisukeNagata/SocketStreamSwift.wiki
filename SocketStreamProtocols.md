### [SocketStreamProtocols](https://github.com/daisukenagata/SocketStreamSwift/blob/master/SocketStreamSwift/Classes/SocketStreamProtocols.swift)
# English
### A method to check WebSocket communication in a test environment, such as localhost.
```
public protocol MessageInputDelegate { func sendMessage(message: String) }
```
### Receives the return value of Stream.
```
public protocol SocketStreamDelegate: class { func receivedMessage(message: Message) }
```

### Set the read / write function, Stream Stop.
```
public protocol ReadAndWriteToSocket: class {
    func read() ->Data?
    func stopStream()
    func streamUpdate()
    func write(_ data: Data)
    func dequeueWrite(_ data: Data)
    func sendMessage(_ message: String)
}
```

### Reports Stream connection error status.
```
public protocol ErrorUnconnected: class { func errorOccurred() }
```

# Japanease
### localhostなど、テスト環境でWebSocket通信を確認するメソッドです。
```
public protocol MessageInputDelegate { func sendMessage(message: String) }
```
### Streamの返却する値を受け取ります。
```
public protocol SocketStreamDelegate: class { func receivedMessage(message: Message) }
```

### 読み書きの関数、StreamのStopを設定します。
```
public protocol ReadAndWriteToSocket: class {
    func read() ->Data?
    func stopStream()
    func streamUpdate()
    func write(_ data: Data)
    func dequeueWrite(_ data: Data)
    func sendMessage(_ message: String)
}
```

### Streamの接続エラー状態を通知します。
```
public protocol ErrorUnconnected: class { func errorOccurred() }
```