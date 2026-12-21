[Integer\#anybits? \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Integer/i/anybits=3f.html) <br>
anybits?(mask) -> bool

指定したビットのうち1つでも1になっているかを判定するメソッド。

```rb
number = 0b1011

p number.anybits?(0b0001) #=> true
p number.anybits?(0b0100) #=> false
p number.anybits?(0b1011) #=> true
```
