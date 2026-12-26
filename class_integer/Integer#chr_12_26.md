[Integer\#chr \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Integer/i/chr.html) <br>
chr -> String <br>
chr(encoding) -> String

整数を対応する文字に変換するメソッド。言い換えると整数を文字コードとして扱い、その文字を返すメソッド。<br>
引数にエンコーディングを指定することもできる。

```rb
p 65.chr #=> "A"
p 12354.chr(Encoding::UTF_8) #=> "あ"
```
