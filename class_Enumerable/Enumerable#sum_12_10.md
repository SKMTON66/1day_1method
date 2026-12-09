[Enumerable\#sum \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/sum.html) <br>
sum(init=0) -> object <br>
sum(init=0) {|e| expr } -> object

要素の合計を返すメソッド。ブロックを指定した場合、加算する前に各要素にブロックが適用される。

```rb
numbers = [1, 2, 3, 4, 5]

p numbers.sum #=> 15
p numbers.sum { it * 2 } #=> 30
```
