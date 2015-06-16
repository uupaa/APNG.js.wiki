# API

PNG オブジェクトは WebModule 名前空間に配置されています。  
利用時は `window.WebModule.PNG.xxx` と記述してください。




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