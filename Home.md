MP4.js は MP4 ファイルのパースとビルド機能を提供するライブラリです。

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

![](https://gyazo.com/dcc8490f58e987bdb9d40cd963024a45.png)