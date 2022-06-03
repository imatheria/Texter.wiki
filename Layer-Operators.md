## Fill

Example:
```
layer: {
  fill: {
    color: #FCA,
    alpha: .8
    offset: 4px 4px
} }
```
Short-syntax equivalent:
```
layer: {
  fill( #FCA .8 [4px 4px] )
}
```

paints filled text with the given color and alpha. 

The following `key: values`'s are defined for **fill**'s:

---
**color: #RGB | #RGBA | #RRGGBB | #RRGGBBAA**

Example:
```
color: #FC8
color: #FFF6
color: #7fca39
```

defines fill color.

---
**alpha: \<opacity\>**

Example
```
alpha: .5
```

defines the default opacity. If a layer does not provide its own alpha, this one is used.
provide a value between 0 and 1.

---
**blending: \<blending-mode\>**

Example:
```
  blending: subtract
```

defines blending mode of the canvas operation.

-> see [Canvas blendings](Canvas-Blendings)

---
**offset: \<x\> \<y\>**

Example:
```
  offset: 0 20px 
```

displace a phrase by the given x and y values.

---

## Stroke

Example:
```
layer: {
  stroke: {
    color: #FCA,
    thickness: 2pt,
    alpha: .8,
} }
```
Short-syntax equivalent:
```
layer: {
  stroke( #FCA 2pt .8 )
}
```

paints stroked text with the given color, alpha and thickness. 

The following `key: values`'s are defined for **stroke**'s:

---
**color: #RGB | #RGBA | #RRGGBB | #RRGGBBAA**

Example:
```
color: #FC8
color: #FFF6
color: #7fca39
```

defines stroke color.

---
**thickness: \<size\>**

defines thickness of the stroke. Default unit is `pt`.

---
**alpha: \<opacity\>**

defines opacity of the canvas operation.

---
**blending: \<blending-mode\>**

Example:
```
  blending: subtract
```

defines blending mode of the canvas operation.

-> see [Canvas blendings](Canvas-Blendings)

---
**offset: \<x\> \<y\>**

Example:
```
  offset: 0 20px 
```

displace a phrase by the given x and y values.

---

## Blur

Example:
```
layer: {
  blur: { 
    type: linear,
    color: #000,
    size: .5ex,
    alpha: .8,
} }
```
Short-syntax equivalent:
```
layer: {
  blur( linear #000 5ex .8 )
}
```

paints blurred text with the given color, alpha and size. 

The following `key: values`'s are defined for **blur**'s:

---
**type: css | linear | thin | bold | star**

defines type of the blur effect. Default is `css`.

Description:
* css: Uses browsers way of generating shadows. This is the fastest, but a little unclean sometimes.
* thin, linear, bold: These 3 calculate the blur effect in javascript on the CPU. This means they are quite slow, but cleaner than the css. ones.
* star: Also calculated in js on the CPU, but much faster due to its simplicity.

Have a look at them in a [example]().

---
**size: \<size\>**

defines size / boundary of the blur. Default unit is `em`.

---
**color: #RGB | #RGBA | #RRGGBB | #RRGGBBAA**

defines blur color.

---
**thickness: \<size\>**

defines thickness of the underlying stroke for the blur. Default unit is `pt`.

---
**alpha: \<opacity\>**

defines opacity of the canvas operation.

---
**blending: \<blending-mode\>**

defines blending mode of the canvas operation.

-> see [Canvas blendings](Canvas-Blendings)

---
**offset: \<x\> \<y\>**

Example:
```
  offset: 0 20px 
```

displace painting by the given x and y values.

---

## Texture

Since a texture keeps the alpha channel of the underlying painting, applying texture operation on an empty canvas will result in nothing visible, so you'll need to have an painting operation (fill, stroke or blur) before applying a texture.

Example:
```
layer: {
  blur: { 
    size: 1,
  }
  texture: {
    image: seamless_texture.jpg
} }
```
Short-syntax equivalent:
```
layer: {
  blur( 0.5ex )
  texture( seamless_texture.jpg )
}
```
paints will be overlayed with texture. The alpha channel of the given painting will be kept while its color will disappear, it becomes textured. Thus, we can omit color definition for the blur-operation (default color will be used) because it wont be seen anyway. 

The following `key: values`'s are defined for **texture**'s:

---
**image: \<filename\>**

defines the (seamless) image file.

---
**alpha: \<opacity\>**

Example
```
alpha: .5
```

defines the opacity of texture in the overlay operation. If it is below 1.0, the colors of the underlying paint will stay visible.
Provide a value between 0 and 1.

---
**blending: \<blending-mode\>**

defines blending mode of the canvas operation.

-> see [Canvas blendings](Canvas-Blendings)
