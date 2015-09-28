## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

- [MP4.parse](#mp4parse) - MP4 ファイルをパースします


## MP4.parse

MP4.parse(**source**:Uint8Array, **cursor**:UINT32 = 0):MP4BoxObject は **source** をパースし MP4 の box 構造にパースした結果を返します。 

```js
var url = "resource/a.mp4";

//MP4.VERBOSE = true;
//global["BENCHMARK"] = true;

TypedArray.toArrayBuffer(url, function(buffer) {
    var mp4box = MP4.parse(new Uint8Array(buffer));
    var duration = mp4box.moov.trak.tkhd.duration; // ms ( mp4box.moov.mvhd.duration からも取得可能です)
    var width    = mp4box.moov.trak.tkhd.width;    // px
    var height   = mp4box.moov.trak.tkhd.height;   // px
});
```