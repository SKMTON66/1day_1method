[Enumerable\#reverse_each \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/reverse_each.html) <br>
reverse_each -> Enumerator<br>
reverse_each {|element| ... } -> self

書く要素に対して逆順にブロックを評価する。

```rb
numbers = [1, 2, 3, 4, 5, 6]

numbers.reverse_each { p it }
#=> 6
#=> 5
#=> 4
#=> 3
#=> 2
#=> 1
```
