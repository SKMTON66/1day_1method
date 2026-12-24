[Integer\#ceil \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Integer/i/ceil.html) <br>
ceil(ndigits = 0) -> Integer

指定した桁数で切り上げた整数を返すメソッド。

```rb
num = 123.456

p num.ceil(1) #=> 123.5
p num.ceil(2) #=> 123.46
p num.ceil #=> 124
p num.ceil(-1) #=> 130
```
