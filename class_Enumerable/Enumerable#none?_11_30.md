[Enumerable\#none? \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/none=3f.html) <br>
none? -> bool <br>
none? {|obj| ... } -> bool <br>
none?(pattern) -> bool <br>

ブロックを指定しない場合はEnumerableオブジェクトのすべての要素が偽であれば真を返す。ひとつでも真の要素があれば偽を返す。<br>
ブロックを指定した場合、Enumerableオブジェクトのすべての要素をブロックで評価した結果がすべて偽であれば真を返す。ひとつでも真の要素があれば偽を返す。

```rb
names = %w(Alice Bob Charlie)

p names.none? { it == "David" } #=> true
p names.none? { it == "Bob" } #=> false
```
