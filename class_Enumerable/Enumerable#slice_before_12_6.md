[Enumerable\#slice_before \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/slice_before.html) <br>
slice_before(pattern) -> Enumerator<br>
slice_before {|elt| bool } -> Enumerator

特定の条件に一致する要素の手前で区切ってチャンク化(グループ化)するメソッド。

```rb
numbers = [1, 2, 3, 4, 5, 5, 7, 9, 6]

p numbers.slice_before(&:even?).to_a #=> [[1], [2, 3], [4, 5, 5, 7, 9], [6]]
p numbers.slice_before(&:odd?).to_a #=> [[1, 2], [3, 4], [5], [5], [7], [9, 6]]
```
