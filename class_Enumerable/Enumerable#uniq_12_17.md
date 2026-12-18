[Enumerable\#uniq \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/uniq.html) <br>
uniq -> Array <br>
uniq { |item| ... } -> Array

selfから重複した値を取り除いた配列を返す。

```rb
ary = [1, 2, 2, 3, 4, 5, 5]

p ary.uniq #=> [1, 2, 3, 4, 5]
```
