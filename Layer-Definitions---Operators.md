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

-> see [Layer Operator description](Layer-Operators)

