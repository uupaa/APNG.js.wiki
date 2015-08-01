## Namespace

PNG オブジェクトは、WebModule 名前空間以下に配置(`GLOBAL.WebModule.PNG`)されています。  
[GLOBAL 名前空間](https://github.com/uupaa/WebModule/wiki/WebModuleIdiom)に直接配置(`GLOBAL.PNG`)するには、PNG.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を実行してください。

## API

```js
var PNG = {
    "parse":    PNG_parse,  // PNG.parse(source:Uint8Array, cursor:UINT32 = 0, options:Object = {}):PNGParseDataObject|null
    "decode":   PNG_decode, // PNG.decode(source:Uint8Array, data:PNGParseDataObject):PNGParseDataObject|null
    "render":   PNG_render, // PNG.render(ctx:CanvasRenderingContext2D,
                            //            frameIndex:UINT16,
                            //            frameData:APNGFrameDataObject,
                            //            frameImage:HTMLCanvasElement|HTMLImageElement,
                            //            previousFrameData:APNGFrameDataObject,
                            //            previousFrameImageData:ImageData|null):ImageData|null
    "CHECK_CRC": false      // PNG.CHECK_CRC Boolean = false - enable CRC error check.
};
```

```js
PNGFrame["COLOR_BAR"] = false;         // color bar mode
PNGFrame["prototype"] = {
    "constructor":  PNGFrame,          // new PNGFrame(...):PNGFrame
    "toJSON":       PNGFrame_toJSON,   // PNGFrame#toJSON():Object
    "add":          PNGFrame_add,      // PNGFrame#add(zlib:Uint8Array):void
    "decode":       PNGFrame_decode,   // PNGFrame#decode(palette:Uint32Array, tRNS:RRGGBBInteger, gamma:Number):void
};
```

coming soon