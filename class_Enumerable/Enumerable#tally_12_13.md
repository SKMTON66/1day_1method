[Enumerable\#tally \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/tally.html) <br>
tally -> Hash <br>
tally(hash) -> Hash

要素がそれぞれ何回出現したかを数え、ハッシュとして返すメソッド。

```rb
numbers = [1, 1, 2, 3, 3, 3, 4, 5, 5]

p numbers.tally #=> {1 => 2, 2 => 1, 3 => 3, 4 => 1, 5 => 2}
```
