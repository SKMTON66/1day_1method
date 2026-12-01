[Enumerable\#one? \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/one=3f.html) <br>
one? -> bool <br>
one? {|obj| ... } -> bool <br>
one?(pattern) -> bool <br>

条件に一致する要素がちょうど1つだけ存在するかを判定するメソッド。

```rb
names = %w(Alice Bob Charlie Alice)

p names.one? { it == "Alice" } #=> false
p names.one? { it == "Bob" } #=> true
p [true, false, false].one? #=> true
p [true, false, true].one? #=> false
```
