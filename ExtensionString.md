### [ExtensionString](https://github.com/daisukenagata/SocketStreamSwift/blob/master/SocketStreamSwift/Classes/ExtensionString.swift)
# English
### Format the characters.
``` 
\n = Line feed
\r = Carriage return
\0 = null character
 func replacing() -> String {
        return self.replacingOccurrences(of: "\n", with: "")
            .replacingOccurrences(of: "\r", with: "")
            .replacingOccurrences(of: "\0", with: "")
    }
```

### Create base64 String type.
``` 
func sha1Base64() -> String {
　　　　 // SHA-1 generates a 160-bit (20-byte) hash value
        var data = self.data(using: String.Encoding.utf8)!
        var digest = [UInt8](repeating: 0, count:Int(CC_SHA1_DIGEST_LENGTH))
　　　　　// withUnsafeBytes Convert to fixed-length type object
        data.withUnsafeBytes {
            _ = CC_SHA1($0.baseAddress, CC_LONG(data.count), &digest)
        }
        // The hash value of SHA-1 is returned as base64EncodedString by CC_SHA1 method.
        return Data.init(digest).base64EncodedString()
    }
``` 

### Base64EncodedString the random UUID.
```
func generateWebSocketKey() -> String {
        let data = NSUUID().uuidString.data(using: String.Encoding.utf8)
        let baseKey = data?.base64EncodedString(options: NSData.Base64EncodingOptions(rawValue: 0)) ?? ""
        return baseKey
    }
```
# Japanease
### 文字の整形します。

``` 
\n = ラインフィード
\r = キャリッジリターン
\0 = null文字
 func replacing() -> String {
        return self.replacingOccurrences(of: "\n", with: "")
            .replacingOccurrences(of: "\r", with: "")
            .replacingOccurrences(of: "\0", with: "")
    }
```

### base64をString型を作成します。
``` 
func sha1Base64() -> String {
　　　　 // SHA-1は、160ビット（20バイト）のハッシュ値を生成する
        var data = self.data(using: String.Encoding.utf8)!
        var digest = [UInt8](repeating: 0, count:Int(CC_SHA1_DIGEST_LENGTH))
　　　　　// withUnsafeBytes 固定長の型のオブジェクトに変換
        data.withUnsafeBytes {
            _ = CC_SHA1($0.baseAddress, CC_LONG(data.count), &digest)
        }
        // CC_SHA1メソッドでSHA-1のハッシュ値をbase64EncodedStringで返却しています。
        return Data.init(digest).base64EncodedString()
    }
``` 

### ランダムのUUIDをbase64EncodedStringします。
```
func generateWebSocketKey() -> String {
        let data = NSUUID().uuidString.data(using: String.Encoding.utf8)
        let baseKey = data?.base64EncodedString(options: NSData.Base64EncodingOptions(rawValue: 0)) ?? ""
        return baseKey
    }
```