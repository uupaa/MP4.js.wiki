MP4 のファイルフォーマットを読み解くには、以下の公式ドキュメントを参照してください。

これらの pdf はネットで見つかるはずです。

- ISO/IEC 14496-12:2005(E)
- ISO/IEC 14496-15

14496-12 には MP4 の Box 構造について記述があります。14496-15 は 14496-12 に対して H264(AVC)を格納するための拡張です。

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
- UINT8[4] compatible_brands - この配列は box の終端まで連続しています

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



