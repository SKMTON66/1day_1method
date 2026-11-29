[Enumerable\#minmax_by \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/minmax_by.html) <br>
minmax_by -> Enumerator <br>
minmax_by {|obj| ... } -> [object, object]

ブロックで指定した基準に基づいて最小の要素と最大の要素をセットで取得するメソッド。

```rb
names = %w(Alice Bob Charlie)

p names.minmax_by(&:length) #=> ["Bob", "Charlie"]
```
