Layer definitions are placed inside style definitions 
```
{ ...
  layer: {
    <layer-definition>
  }
}
```
and consist of **Operators** that lead to painting operations on tha javascript canvas, and they consist of definitions for the **WebGL representation** of the layer.

The more operations you define, the longer the redering-process will take. Especially `blur`'s can become very time consuming. But if you have patience, there is no need to care about this.

### Layer Operators
---
**fill**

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
**offset: <x> <y>**

Example:
```
  offset: 0 20px 
```

displace a phrase by the given x and y values.

---

**stroke** Operation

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
**color: **

defines stroke color.

---
**thickness: <size>**

defines thickness of the stroke. Default unit is `pt`.

---
**alpha: <opacity>**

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
**offset: <x> <y>**

Example:
```
  offset: 0 20px 
```

displace a phrase by the given x and y values.

---


