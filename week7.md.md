# JavaScript 中的定點組合器
```
Lambda 演算可以讓您更深入地了解函數的工作原理以及它們之間的關係。
定點組合器可以幫助你實現遞歸。
作為一名軟件工程師，學習新的東西會讓你變得更強大、更好。
滾動到底部以了解實際應用。
```
## 定點組合器
```
y f = f ( y f)

```
```
對於所有fwherey是一個組合器，f是一個函數並且space是一個函數應用程序

y f = f ( y f) 
    = f (f ( y f)) 
    = f (f (f ( y f))) 
    = ...
這種展開就是遞歸
```

## U組合器
```
是最簡單的定點組合器
U g := gg
U = λg.(gg)

其中λg。是lambda 抽象，它是匿名函數的定義，它接受一個參數g並將其代入其表達式。
```
## Z組合器
```
Lambda 微積分中的 Z 組合子
Z := λg.(λx.g ( λv. ((xx) v ))) (λx.g ( λv. ((xx) v )))
```

## U、Y 和 Z 之間的聯繫
```
U = g => g(g) // recursion is strict, must curry
Y = g => g( () => Y(g) ) // we made the recursion 'lazy'
Z = g => v => g(Z(g))(v) // explicit currying makes it 'lazy'
```


