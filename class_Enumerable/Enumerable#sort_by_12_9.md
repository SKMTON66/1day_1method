[Enumerable\#sort_by \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/sort_by.html) <br>
sort_by -> Enumerator <br>
sort_by {|item| ... } -> [object]

ブロックの戻り値を基準にして要素を並び替えるメソッド。

```rb
names = %w(Bob Alice Charlie)

p names.sort_by { it.length } #=> ["Bob", "Alice", "Charlie"]
p names.sort_by { - it.length } #=> ["Charlie", "Alice", "Bob"]
```
