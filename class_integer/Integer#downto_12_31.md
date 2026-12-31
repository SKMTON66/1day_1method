[Integer\#downto \(Ruby 4\.1 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Integer/i/downto.html) <br>
downto(min) {|n| ... } -> self <br>
downto(min) -> Enumerator

selfからminまで1ずつ減らしながらブロックを繰り返し実行する。self < min なら何もしない。

```rb
10.downto(1) { p it }
#=> 10
#=> 9
#=> 8
#=> 7
#=> 6
#=> 5
#=> 4
#=> 3
#=> 2
#=> 1
```
