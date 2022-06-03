style definitions are placed inside `{}` braces 

The following `key: values`'s are defined for styles:

---
### font: \<font\> | \<filename\>

Example:
```
font: Sans-Serif
font: my_font.ttf
font: examples/fonts/my_font.ttf
```
if value is an existing font on the system or in the browser, it is used. Otherwise value is treatened as a filename. filename can include a path. Texter always will try to load files from the server. If there is none, it wont throw an error but just wait for you to drop the requested file.

---
### color: #RGB | #RGBA | #RRGGBB | #RRGGBBAA 

Example:
```
color: #FC8
color: #FFF6
color: #7fca39
```
defines the default text color used in the underlying layers.
If an operator doesn't define a color, this one is used.

---
### linespacing: \<distance\>
Example:
```
linespacing: .15
```

distance added between lines. Can be negative. Default unit is `ex`
(-> see [unit guide](Unit-Guide) ) 

---
### margin: \<all\> | \<x\> \<y\> | \<top\> \<right\> \<bottom\> \<left\><br>margin-top: \<distance\><br>margin-right: \<distance\><br>margin-bottom: \<distance\><br>mcolor: #FFF6
color: #7fca39
argin-left: \<distance\>

Example
```
margin: 20%
margin: 7% 4%
margin-right: 40%
```

defines the minimum space between screen borders and text. Either apply one value to all four sides, or separated. Default unit is `vw`

(-> see [unit guide](Unit-Guide) ) 


---
### align: center | left | right | top | bottom<br> align-x: left | right | center<br> align-y: top | bottom | center

Example
```
align: top left
align-x: right
align-y: center
```

define the alignment of text 

---
### fade: \<time\> | \<time\> \<time\> | \<time\> \<events\> \<time\> | \<envelope\>
Example
```
fade: 3
fade: 0 4
fade: 1 page 2
fade: [[1 1] word [1 0.5] page [1 0]]
```

defines the default fade. If a layer does not provide its own fade definition, this one is used.

See [defining fades]()

---
### drift: \<x\> \<y\> \<scale\> \<rotation\>
Example
```
drift: 0 0 .1 0
drift: 4 1 0 .2
```

defines the default drift. If a layer does not provide its own drift definition, this one is used.

See [defining drifts]()

---
### alpha: \<opacity\>Example
```
alpha: .5
```

defines the default opacity. If a layer does not provide its own alpha, this one is used.
provide a value between 0 and 1.


