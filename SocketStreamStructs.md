### [SocketStreamStructs](https://github.com/daisukenagata/SocketStreamSwift/blob/master/SocketStreamSwift/Classes/SocketStreamStructs.swift) 
# English
### A structure that references a formatted string.
```
public struct Message {
    public let message: String
    init(message: String) { self.message = message.replacing() }
}
```

### Implements the function definition of WebSocketProtocols and the binary definition.
```
struct Wss {
    static var headerSecKey          = ""
    static let headerUpgrade         = "Upgrade"
    static let headerUpgradeValue    = "websocket"
    static let headerHost            = "Host"
    static let headerConnection      = "Connection"
    static let headerConnectionValue = "Upgrade"
    static let headerProtocol        = "Sec-WebSocket-Protocol"
    static let headerVersion         = "Sec-WebSocket-Version"
    static let headerVersionValue    = "13"
    static let headerExtension       = "Sec-WebSocket-Extensions"
    static let headerKey             = "Sec-WebSocket-Key"
    static let headerOrigin          = "Origin"
    static let headerAccept          = "Sec-WebSocket-Accept"
    static let maxReadLength : Int   = 4096
    static let FinMask       : UInt8 = 0x80
    static let textFrame     : UInt8 = 0x1
    static let PayloadLenMask: UInt8 = 0x7F
}
```

### Prepare a property to send a message.
```
struct CompressionState {
   
    var serverMaxWindowBits = 15
    var decompressor:Decompressor? = nil
}

```
# Japanese
### 整形された文字列を参照する構造体です。
```
public struct Message {
    public let message: String
    init(message: String) { self.message = message.replacing() }
}
```

### WebSocketProtocolsの関数定義、バイナリの定義を実施しています。
```
struct Wss {
    static var headerSecKey          = ""
    static let headerUpgrade         = "Upgrade"
    static let headerUpgradeValue    = "websocket"
    static let headerHost            = "Host"
    static let headerConnection      = "Connection"
    static let headerConnectionValue = "Upgrade"
    static let headerProtocol        = "Sec-WebSocket-Protocol"
    static let headerVersion         = "Sec-WebSocket-Version"
    static let headerVersionValue    = "13"
    static let headerExtension       = "Sec-WebSocket-Extensions"
    static let headerKey             = "Sec-WebSocket-Key"
    static let headerOrigin          = "Origin"
    static let headerAccept          = "Sec-WebSocket-Accept"
    static let maxReadLength : Int   = 4096
    static let FinMask       : UInt8 = 0x80
    static let textFrame     : UInt8 = 0x1
    static let PayloadLenMask: UInt8 = 0x7F
}
```

### メッセージを送信するプロパティを準備します。
```
struct CompressionState {
   
    var serverMaxWindowBits = 15
    var decompressor:Decompressor? = nil
}

```