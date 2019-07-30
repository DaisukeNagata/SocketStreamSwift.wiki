### [SocketStream](https://github.com/daisukenagata/SocketStreamSwift/blob/master/SocketStreamSwift/Classes/SocketStream.swift)

# English
### Set the URL and port.
### Set the Observer to detect the background and foreground of the app.
``` 
   public init(url: URL, hostNumber: UInt32) {}
```

### Called when you set the Observer to detect the background and foreground of the app.
```
 public func changedAppStatus(_ notification: Notification) {}
```

### Implement settings for readStream and writeStream.
```
 public func networkAccept() {}
```

### Set the prescribed header in WebSocetProtocol.
```
 public func httpBodySetting()
```

### Clear the readStream and writeStream settings.
```
 public func cleanup() {}
```

### Set the data for reading, call dequeue.
```
private func processInputStream() {}
```

### Check connection status, call method in connection status, get return value.
```
private func processDequeue() {}
```
### Performs a Validat and returns the required return value.
```
private func processCheck(_ buffer: UnsafePointer<UInt8>, bufferLen: Int) -> Int {
```

### Format the buffer and judge the key.
```
private func processValidate(_ buffer: UnsafePointer<UInt8>, bufferLen: Int) -> Int {
  // Perform buffer formatting.
  guard let str = String(data: Data(bytes: buffer, count: bufferLen), encoding: .utf8) else { return -1 }
  let splitArr = str.components(separatedBy: "\r\n")
  // Determine splitArr and process
  splitArr.forEach { st in ...

  // Decompressor class initialization
  compressionState.decompressor = Decompressor()

  // Key determination
  let sha = "\(Wss.headerSecKey)258EAFA5-E914-47DA-95CA-C5AB0DC85B11".sha1Base64()
  let acceptKey = headers[Wss.headerAccept.lowercased()]
  guard sha == acceptKey ?? "" else { return -1 }

　return 0
}
```

### Create decompress of Decompressor class, create NSMutableData, call method.
```
private func processOneRawMessage(inBuffer buffer: UnsafeBufferPointer<UInt8>) {}
```

### Notify SocketStreamDelegate.
``` 
private func processResponse(_ mutableBuffer: NSMutableData) {}
```
### Read / write and reconnect interface
``` 
extension SocketStream: ReadAndWriteToSocket {}
```

### Local host interface
``` 
extension SocketStream {}
```

### Error sponsor interface
``` 
extension SocketStream: ErrorUnconnected {}
```

# Japanease
### URLとPortの設定をします。
### Observerを設定して、アプリのバックグラウンドとフォアグラウンドを検知します。
``` 
   public init(url: URL, hostNumber: UInt32) {}
```

###  Observerを設定して、アプリのバックグラウンドとフォアグラウンドを検知した場合に呼ばれます。
```
 public func changedAppStatus(_ notification: Notification) {}
```

### readStreamとwriteStreamの設定を実施します。
```
 public func networkAccept() {}
```

###  WebSocetProtocolで規定headerの設定を実施します。
```
 public func httpBodySetting()
```

### readStreamとwriteStreamの設定をクリアーします。
```
 public func cleanup() {}
```

### 読み込み用のデータを設定、デキューの呼び出します。
```
private func processInputStream() {}
```

### 接続状態を確認、接続状態でメソッド呼び出し、返却値を得ます。
```
private func processDequeue() {}
```
### Validatを行い必要な返却値を返します。
```
private func processCheck(_ buffer: UnsafePointer<UInt8>, bufferLen: Int) -> Int {
```

### bufferの整形を行い鍵の判定します。
```
private func processValidate(_ buffer: UnsafePointer<UInt8>, bufferLen: Int) -> Int {
  // bufferの整形を行います。
  guard let str = String(data: Data(bytes: buffer, count: bufferLen), encoding: .utf8) else { return -1 }
  let splitArr = str.components(separatedBy: "\r\n")
  // splitArrの判定を行い、処理
  splitArr.forEach { st in ...

  // Decompressorクラスの初期化
  compressionState.decompressor = Decompressor()

  //鍵の判定
  let sha = "\(Wss.headerSecKey)258EAFA5-E914-47DA-95CA-C5AB0DC85B11".sha1Base64()
  let acceptKey = headers[Wss.headerAccept.lowercased()]
  guard sha == acceptKey ?? "" else { return -1 }

　return 0
}
```

### Decompressorクラスのdecompressを作成して、NSMutableDataを作成、メソッドをコールします。
```
private func processOneRawMessage(inBuffer buffer: UnsafeBufferPointer<UInt8>) {}
```

### SocketStreamDelegateに通知します。
``` 
private func processResponse(_ mutableBuffer: NSMutableData) {}
```

### 読み書きおよび再接続のインターフェース
``` 
extension SocketStream: ReadAndWriteToSocket {}
```

### ローカルホストのインターフェース
``` 
extension SocketStream {}
```

### エラーレスポンスのインターフェース
``` 
extension SocketStream: ErrorUnconnected {}
```
