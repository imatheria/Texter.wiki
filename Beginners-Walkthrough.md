# Beginners Walkthrough

The simplest use-case is loading pure text as a script. Dropping a text file containing

```
Hello Text
```

will render and display the words with a default font, white as default color and a 10% default margin.

To use your own font, you add a style definition to the script within curly braces `{}` and are done in Object-Notation, like JSON (JavaScript-Object-Notation), but being a bit more tolerant than JSON.

```
{ font: my_font.ttf }
Hello Text
```

Now, after dropping the script-file, the font file will be requested. So you either drop the my_font.ttf file into the browser-window or you place it on the server next to the texter.html file to make Texter auto-load the file.


Lets use some more style definitions, such as
```
{ font: my_font.ttf, color: #FC0, margin: 20%, linespacing: -0.25 }
Hello
Text
```

-> full description of all style commands in the [style-definitions](link). 

The example above still uses the default layer, which just displays filled text. Lets define our own layer:
```
{ font: my_font.ttf, 
  margin: 20%, 
  layer: {
    stroke: { color: #FC0 }
} }
Hello Text
```

now you'll get stroked text instead of filled. A layer contains painting-definitions, called **operations**. If a layer contains multiple operations, they are painted the in order you write them, so one will overpaint the other ones. Imagine the result of the following layer definition.

```
{ font: my_font.ttf, 
  layer: {
    blur: { color: #000, size: .5em }
    stroke: { color: #FC0 }
    fill: { color: #DDD, alpha: 0.2 }
} }
Hello Text
```

Result: Yellow stroked text with almost transparent light grey filling on black shadow (blur).

Hence operations are painting functions, there is a short-syntax for them. The following style definition, is equivalent to the one above
```
{ font: my_font.ttf, 
  layer: {
    blur( #000 .5em )
    stroke( #FC0 )
    fill( #DDD, 0.2 )
} }
Hello Text
```

-> see full description of all operations and their short-syntax in the [operation](documentation). 

A style may contain multiple layers, so lets do some more
```
{ font: my_font.ttf, 
  layer: {
    blur: { color: #000, size: .5em }
    stroke: { color: #FC0 }
    fade: 1 3
  }
  layer: {
    fill: { color: #DDD, alpha: .5 }
    blur: { color: #000, size: .1em, alpha: .5 }
    fade: 2 2
} }
Hello Text
```

Operators are painting functions running on the javascript canvas, which all take place on the CPU and thus are pre-rendered. A layer results in a WebGL Texture, which actions all take place in the GPU at runtime.

In this example we added `fade` definitions. The first layer takes 1 second to fade in and 3 to fade out. The scond layer comes in a little slower, 2 seconds fade-in and 2 seconds dafe-out. 


finally, a big last style example:
```
{	color: #FFFFFF
	margin: 12%
	layer: {
		blur( #96F .1 1 4)
		texture: { file: examples/images/FloorsMixedSize0018_matrix_seamless.png, operation: multiply }
	}
	layer: {
		blur( #00F .06 1 4)
		texture: { file: examples/images/FloorsMixedSize0018_matrix_seamless.png, operation: multiply }
		blend: add
	}
	layer: {
		blur( #F88 .04 1 4)
		texture: { file: examples/images/FloorsMixedSize0018_matrix_seamless.png, operation: multiply }
		blend: add
	}
	layer: {
		blur( #FFF .02 1 4)
		texture: { file: examples/images/FloorsMixedSize0018_matrix_seamless.png, operation: multiply }
		blend: add
	}
	layer: {
		stroke( #FFF 4 1 )
		texture: { file: examples/images/FloorsMixedSize0018_matrix_seamless.png, alpha: 0.5, operation: subtract }
	}
}
TEXTER
```
this one displays the texter logo.

rendering multiple pages of texts with this style will take loooooong time to render due all the blur and texture operations. Especially blur operations result in long rendering time.

On a 4k Screen, i ran into some "Out-Of-Memory"-Exceptions in Firefox doing stuff like this. But a browser restart solved it.

Now you surely want to add a background image. These are defined inside `<>` braces. Just write:
```
< image: some_galaxies.jpg, fade: 5 >
{ font: my_font.ttf, 
  layer: {
    blur: { color: #000, size: .5em }
    stroke: { color: #FC0 }
    fade: 1 3
  }
  layer: {
    fill: { color: #DDD, alpha: .5 }
    blur: { color: #000, size: .1em, alpha: .5 }
    fade: 2 2
} }
Hello Stars
```

The image file you enter will be requested the same way as font files and can be dropped also.

The fade definition on the image just let it take 5 seconds fade-in to become fully visible. And another 5 seconds to fade-out. In case of background images, drifts become interesting. Lets define one: 

```
< image: some_galaxies.jpg, fade: 5, drift: 0 0 0.1 0 >
...
```

A drift takes four parameters, separated by **spaces**, not commas, due to it would break the object-notation. The parser wouldn't know how to interpret this and throw a syntax error at you. 

The four drifts-values define movements in the following order: x y scale rotation. In the above example we only set a scale-drift, which enables the background image to become bigger or smaller. It will look like moving slowly into the image. Try a negative value instead.

-> see full description of all image definitions [here](documentation). 
 