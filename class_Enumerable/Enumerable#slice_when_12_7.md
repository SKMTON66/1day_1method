[Enumerable\#slice_when \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/slice_when.html) <br>
slice_when {|elt_before, elt_after| bool } -> Enumerator

配列などの要素を指定した条件に応じてグループ分けするメソッド。

```rb
numbers = [1, 2, 3, 4, 5, 5, 7, 9, 6]

p numbers.slice_when { |a, b| a + 1 != b}.to_a #=> [[1, 2, 3, 4, 5], [5], [7], [9], [6]]
```
