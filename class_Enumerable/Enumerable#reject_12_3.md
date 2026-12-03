[Enumerable\#reject \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/reject.html) <br>
reject -> Enumerator <br>
reject {|item| ... } -> [object]

各要素に対してブロックを評価し、その値が偽であった要素を集めた新しい配列を返すメソッド。

```rb
numbers = [1, 2, 3, 4, 5, 6]

p numbers.reject {it.even?} #=> [1, 3, 5]
p numbers.reject {it.odd?} #=> [2, 4, 6]
```
