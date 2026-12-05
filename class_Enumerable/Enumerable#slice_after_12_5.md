[Enumerable\#slice_after \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/slice_after.html) <br>
slice_after(pattern) -> Enumerator <br>
slice_after {|elt| bool } -> Enumerator

指定した条件に当てはまったところで、配列を区切るメソッド。

```rb
numbers = [1, 2, 3, 4, 5, 5, 7, 9, 6]

p numbers.slice_after(&:even?).to_a #=> [[1, 2], [3, 4], [5, 5, 7, 9, 6]]
p numbers.slice_after(&:odd?).to_a #=> [[1], [2, 3], [4, 5], [5], [7], [9], [6]]
```
