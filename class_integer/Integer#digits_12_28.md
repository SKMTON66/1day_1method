[Integer\#digits \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Integer/i/digits.html) <br>
digits -> [Integer] <br>
digits(base) -> [Integer]

整数を1桁ずつ分解して、配列にするメソッド。1の位から順番に配列へ格納される。<br>
baseは基数を指定できる。

```rb
p 12345.digits #=> [5, 4, 3, 2, 1]
p 8.digits(2) #=> [0, 0, 0, 1]
```
