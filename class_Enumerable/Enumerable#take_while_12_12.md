[Enumerable\#take_while \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/take_while.html) <br>
take_while -> Enumerator <br>
take_while {|element| ... } -> Array

ブロックの要素が真である間だけ、要素を先頭から取得するメソッド。

```rb
numbers = [1, 2, 3, 4, 5]

p numbers.take_while { it < 3 } #=> [1, 2]
p numbers.take_while { it <= 3 } #=> [1, 2, 3]
```
