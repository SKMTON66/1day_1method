[Enumerable\#to_set \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/to_set.html) <br>
to_set(klass = Set, *args) -> Set <br>
to_set(klass = Set, *args, &block) -> Set

Enumerableオブジェクトの要素からSetオブジェクトを作るメソッド。

```rb
ary = [10, 20, 30]

p ary.to_set #=> Set[10, 20, 30]
p ary.to_set { it / 10 } #=> Set[1, 2, 3]
```
