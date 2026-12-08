[Enumerable\#sort \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/sort.html) <br>
sort -> [object] <br>
sort {|a, b| ... } -> [object]

全ての要素を昇順にソートした配列を返すメソッド。

```rb
names = %w(Bob Alice Charlie)

p names.sort #=> ["Alice", "Bob", "Charlie"]
```
