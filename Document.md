MP4 のファイルフォーマットを読み解くには、以下の公式ドキュメントを参照してください。

これらの pdf はネットで見つかるはずです。

- ISO/IEC 14496-12:2005(E)
- ISO/IEC 14496-15

MP4 の元となった Apple の QuickTime のドキュメントにも多くのヒントがあります。MP4 の規格にならなかった ilst box (User Data List)の仕様についてもヒントがあります。

- https://developer.apple.com/library/mac/documentation/QuickTime/QTFF/QTFFChap2/qtff2.html
- [ilst box sepc](https://developer.apple.com/library/mac/documentation/QuickTime/QTFF/QTFFChap2/qtff2.html#//apple_ref/doc/uid/TP40000939-CH204-63839)

14496-12 には MP4 の Box 構造について記述があります。14496-15 は 14496-12 に対して H264(AVC)を格納するための拡張です。

## Box

Box には以下の種類があります。Box は一定のフォーマット(BoxSize + BoxType + BoxData)に従うかぎり拡張が可能です。メーカー拡張によるオレオレBox もありえます。



MP4 コンテナにおける基本構造は Box と呼ばれます。boxSize には Box 全体の長さが記載されています。boxType は 4文字の ASCII コードです。


```
+-------------+-------------+--------------------------------+
| boxSize(32) | boxType(32) | ....                           |
+-------------+-------------+--------------------------------+

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ boxSize は boxSize を含む Box 全体の長さ
```

class FullBox を継承している Box は以下の構造を持ちます。version は 0 または 1 です。flags は基本的に使用しません。

```
+-------------+-------------+------------+-----------+------------+
| boxSize(32) | boxType(32) | version(8) | flags(23) | ...        |
+-------------+-------------+------------+-----------+------------+

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ boxSize は boxSize を含む Box 全体の長さ
```

一般的な MP4 ファイルは、`ftyp`, `mdat`, `moov` の3つの Box を持っています。これらは必須の Box と考えても良いでしょう。

`moov` に video track と audio track が格納されています。`mdat` に再生時刻やフレーム情報などのメタデータが格納されています。


## ftyp

ftyp は以下の構造を持ちます。

- UINT32   boxSize
- UINT8[4] boxType
- UINT32   major_brand
- UINT32   minor_version
- UINT8[4] compatible_brands - Box の終端まで配列が続いているため、4byteずつ終端まで読み込みます

```js
    // brand list: https://github.com/uupaa/MP4.js/wiki/Document#brand-list
    var major_brand   = _read4Text(boxView);
    var minor_version = _read4(boxView);
    var compatible_brands = [];
    for (var i = boxView.cursor, iz = boxView.source.length; i < iz; i += 4) {
        compatible_brands.push( _read4Text(boxView) );
    }
```

### Brand List

- `isom`    = ISO 14496-1 Base Media.
- `iso2`    = ISO 14496-12 Base Media.
- `mp41`    = ISO 14496-1 version 1.
- `mp42`    = ISO 14496-1 version 2.
- `qt  `    = quicktime movie.
- `avc1`    = H264.
- `3gp` + ? = 3G MP4 profile.
- `mmp4`    = 3G Mobile MP4.
- `M4A `    = Apple AAC audio w/ iTunes info.
- `M4P `    = AES encrypted audio
- `M4B `    = Apple audio w/ iTunes position.
- `mp71`    = ISO 14496-12 MPEG-7 meta data.



