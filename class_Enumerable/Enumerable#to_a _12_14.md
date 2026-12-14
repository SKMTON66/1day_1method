[Enumerable\#entries, Enumerable\#to_a \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/entries.html) <br>
to_a(*args) -> [object] <br>
entries(*args) -> [object]

全ての要素を含む配列を返すメソッド。

```rb
user = {name: "Alice", age: 25}

p user.to_a #=> [[:name, "Alice"], [:age, 25]]

p (1..5).to_a #=> [1, 2, 3, 4, 5]
```
