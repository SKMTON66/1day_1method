[Integer\#allbits? \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Integer/i/allbits=3f.html) <br>
allbits?(mask) -> bool

指定したビットがすべて1になっているかを判定するメソッド。

```ruby
number = 0b1011

p number.allbits?(0b1011) #=> true
p number.allbits?(0b1001) #=> true
p number.allbits?(0b0101) #=> false
```
