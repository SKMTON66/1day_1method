[Enumerable\#partition \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/partition.html) <br>
partition -> Enumerator<br>
partition {|item| ... } -> [[object], [object]]

各要素を条件を満たす要素と満たさない要素の2つのグループに分割するメソッド。

```rb
numbers = [1, 2, 3, 4, 5, 6]

p numbers.partition { it.even? } #=> [[2, 4, 6], [1, 3, 5]]
p numbers.partition { it % 3 == 0 } #=> [[3, 6], [1, 2, 4, 5]]
```
