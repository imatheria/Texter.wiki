style definitions are placed inside <> braces 

The following `key: values`'s are defined for styles:

---
### font: \<font\> | \<filename\>

Example
```
font: Sans-Serif
font: examples/fonts/my_font.ttf
```
if value is an existing font on the system or in the browser, it is used. Otherwise value is treatened as a filename. filename can include a path. Texter always will try to load files from the server. If it is not there, it wont throw anb error, it just waits for you to drop the file.

---
`color: #RGB|#RGBA|#RRGGBB|#RRGGBBAA`

default text color used in the underlying layers.
If an operator doesn't define a color, this one is used.

---
`linespacing: <distance>`

distance added between lines. Can be negative. 

---
`margin: <all> | <x> <y> | <top> <right> <bottom> <left> `
`margin-top: <distance>`
`margin-right: <distance>`
`margin-bottom: <distance>`
`margin-left: <distance>`

defines the minimum space between screen borders and text. Eiter apply one value to all four sides, or separated. 

See measurements on how to define sizes and distances. 


---
`align: <where> | <where>`
`align-x: <where>`
`align-y: <where>`

top | left | bottom | right
defines the minimum space between screen borders and text. Eiter apply one value to all four sides, or separated. 

See measurements on how to define sizes and distances. 


---
`fade: <time> | <time> <time> | <time> <events> <time> | <envelope>`

defines the default fade. If a layer does not provide its own fade definition, this one is used.

See [defining fades]()

---
`drift: <x> <y> <scale> <rotation>`

defines the default drift. If a layer does not provide its own drift definition, this one is used.

See [defining drifts]()

