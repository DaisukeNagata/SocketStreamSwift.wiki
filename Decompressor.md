
### [Decompressorクラス](https://github.com/daisukenagata/SocketStreamSwift/blob/master/SocketStreamSwift/Classes/Decompressor.swift)
# English
```
In the SocketStreamSwiftm library,

Processing to cast UnsafePointer <UInt8> type to the input Data type is performed.
```

### Create structure of z_stream
```
// Prepare gzip compression / decompression using the inflateInit2 () function to use the decryption method.
// If you enter a negative number such as -CInt (compressionState.serverMaxWindowBits), extra data will not be output.
// The checksum calculation is also omitted without the header. You can use zlib to compress and decompress the data part.

private var strm = z_stream()
inflateInit2_(&strm, -CInt(compressionState.serverMaxWindowBits), ZLIB_VERSION,Int32(MemoryLayout<z_stream>.size))
```


### Set the character buffer with the first try decompress
```
try decompress(bytes: bytes, count: count, out: &decompressed)
```
 
### The second time is reset with the initialization value of UInt8.
```
let tail:[UInt8] = [0x00, 0x00, 0xFF, 0xFF]

try decompress(bytes: tail, count: tail.count, out: &decompressed)
```


### Set the remaining amount of input pointer and input data, and the remaining amount of output pointer and output buffer.
```
Input pointer

strm.next_in = UnsafeMutablePointer<UInt8>(mutating: bytes)

Remaining amount of input data

strm.avail_in = CUnsignedInt(count)

Output pointer

strm.next_out = UnsafeMutablePointer<UInt8>(&buffer)

Output buffer remaining capacity

strm.avail_out = CUnsignedInt(buffer.count)
```

### Implement the decryption function inflate.
```
let res = inflate(&strm, 0)

If it matches Z_OK, function processing will be successful.

guard res == Z_OK else { return }
```

### append byteCount
```
UnsafePointer <UInt8> A correct byteCount is created by using Int (strm. Avail_out) (remaining capacity of output buffer) for the count number of pointers.
let byteCount = buffer.count - Int(strm.avail_out)
It is set as an argument in the append function using the inout function.
out.append(buffer, count: byteCount)
```
# Japanease
```
SocketStreamSwiftmライブラリーでは、

UnsafePointer<UInt8>型を入力されたData型にキャストする処理を実施しています。
```

### z_streamの構造体を作成
```
private var strm = z_stream()

gzip 形式の圧縮・伸長のついて、inflateInit2() 関数を使用して復号化のメソッドを使用する準備をします。
-CInt(compressionState.serverMaxWindowBits)のような負数を入れると余計なデータが出力されません。
ヘッダも付かずにチェックサム計算も省かれます。データ部分の圧縮と解凍にzlibを利用出来ます。
inflateInit2_(&strm, -CInt(compressionState.serverMaxWindowBits), ZLIB_VERSION, Int32(MemoryLayout<z_stream>.size))
```


### １回目のtry decompressで文字のbufferを設定
```
try decompress(bytes: bytes, count: count, out: &decompressed)
```
 
### ２回目にUInt8の初期化値でリセットします。
```
let tail:[UInt8] = [0x00, 0x00, 0xFF, 0xFF]

try decompress(bytes: tail, count: tail.count, out: &decompressed)
```


### 入力ポインタと入力データの残量、出力ポインタと出力バッファの残量を設定します。
```
入力ポインタ

strm.next_in = UnsafeMutablePointer<UInt8>(mutating: bytes)

入力データの残量

strm.avail_in = CUnsignedInt(count)

出力ポインタ

strm.next_out = UnsafeMutablePointer<UInt8>(&buffer)

出力バッファの残量

strm.avail_out = CUnsignedInt(buffer.count)
```

### 復号関数inflateを実施します。
```
let res = inflate(&strm, 0)

Z_OKと一致する場合は関数処理が成功になります。

guard res == Z_OK else { return }
```

### byteCountをappend
```
UnsafePointer<UInt8>ポインタのカウント数をInt(strm.avail_out)(出力バッファの残量)で正しいbyteCountを作成しています。
let byteCount = buffer.count - Int(strm.avail_out)
inout関数を利用して、append関数で引数に設定しています。
out.append(buffer, count: byteCount)
```