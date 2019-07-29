### [SocketStream](https://github.com/daisukenagata/SocketStreamSwift/blob/master/SocketStreamSwift/Classes/SocketStream.swift)

# English
### Set the URL and port.
### Set the Observer to detect the background and foreground of the app.
``` 
   public init(url: URL, hostNumber: UInt32) {}
```


### Implement settings for readStream and writeStream.
```
 public func networkAccept() {}
```

### Clear the readStream and writeStream settings.
```
 public func cleanup() {}
```

### Called when you set the Observer to detect the background and foreground of the app.
```
 public func changedAppStatus(_ notification: Notification) {}
```

### Set the prescribed header in WebSocetProtocol.
```
 public func httpBodySetting()
```

### Base64EncodedString the random UUID.
```
 private func generateWebSocketKey() -> String {}
```

### Set the data for writing and execute writing.
```
 private func dequeueWrite(data: Data) {}
 // Logical disjunction (OR) calculation Wss.FinMask | Wss.textFrame
 let firstByte: UInt8 = Wss.FinMask | Wss.textFrame
 // NSMutableData settings
 let dataLength = data.count
 let frame = NSMutableData(capacity: dataLength + Wss.maxReadLength)
　// Create UnsafeMutableRawPointer
　let buffer = UnsafeMutableRawPointer(frame!.mutableBytes).assumingMemoryBound(to: UInt8.self)
　// Substitution
  buffer[0] = firstByte
  buffer[1] = CUnsignedChar(dataLength)
  buffer[1] |= Wss.FinMask

  let maskKey = UnsafeMutablePointer<UInt8>(buffer + offset)
  offset += MemoryLayout<UInt32>.size
  
  for i in 0..<dataLength {
      // Bit XOR Exclusive OR ^
      buffer[offset] = data[i] ^ maskKey[i % MemoryLayout<UInt32>.size]
      offset += 1
  }

  let writeBuffer = UnsafeRawPointer(frame!.bytes).assumingMemoryBound(to: UInt8.self)
  self.write(Data(bytes: writeBuffer, count: offset))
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

# Japanease
### URLとPortの設定をします。
### Observerを設定して、アプリのバックグラウンドとフォアグラウンドを検知します。
``` 
   public init(url: URL, hostNumber: UInt32) {}
```


### readStreamとwriteStreamの設定を実施します。
```
 public func networkAccept() {}
```

### readStreamとwriteStreamの設定をクリアーします。
```
 public func cleanup() {}
```

###  Observerを設定して、アプリのバックグラウンドとフォアグラウンドを検知した場合に呼ばれます。
```
 public func changedAppStatus(_ notification: Notification) {}
```

###  WebSocetProtocolで規定headerの設定を実施します。
```
 public func httpBodySetting()
```

### ランダムのUUIDをbase64EncodedStringします。
```
 private func generateWebSocketKey() -> String {}
```

### 書き込み用のデータを設定、書き込みを実施します。
```
 private func dequeueWrite(data: Data) {}
 // 論理和（OR）計算 Wss.FinMask | Wss.textFrame
 let firstByte: UInt8 = Wss.FinMask | Wss.textFrame
 // NSMutableDataの設定
 let dataLength = data.count
 let frame = NSMutableData(capacity: dataLength + Wss.maxReadLength)
　// UnsafeMutableRawPointerの作成
　let buffer = UnsafeMutableRawPointer(frame!.mutableBytes).assumingMemoryBound(to: UInt8.self)
　// 代入
  buffer[0] = firstByte
  buffer[1] = CUnsignedChar(dataLength)
  buffer[1] |= Wss.FinMask

  let maskKey = UnsafeMutablePointer<UInt8>(buffer + offset)
  offset += MemoryLayout<UInt32>.size
  
  for i in 0..<dataLength {
      // ビットXOR  排他的論理和 ^
      buffer[offset] = data[i] ^ maskKey[i % MemoryLayout<UInt32>.size]
      offset += 1
  }

  let writeBuffer = UnsafeRawPointer(frame!.bytes).assumingMemoryBound(to: UInt8.self)
  self.write(Data(bytes: writeBuffer, count: offset))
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