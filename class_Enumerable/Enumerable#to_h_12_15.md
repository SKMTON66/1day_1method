[Enumerable\#to_h \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/to_h.html) <br>
to_h(*args) -> Hash<br>
to_h(*args) { ... } -> Hash

selfを[key, value]のペアの配列として解析した結果をhashにして返す。

```rb
user = [[:name, "Bob"], [:age, 20]]

p user.to_h #=> {name: "Bob", age: 20}
```
