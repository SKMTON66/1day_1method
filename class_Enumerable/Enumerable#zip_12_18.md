[Enumerable\#zip \(Ruby 4\.0 リファレンスマニュアル\)](https://docs.ruby-lang.org/ja/latest/method/Enumerable/i/zip.html) <br>
zip(*lists) -> [[object]] <br>
zip(*lists) {|v1, v2, ...| ...} -> nil

selfと引数の各要素を同じ位置同士でペアにして、配列の配列を作るメソッド。

```rb
p [1, 2, 3].zip([4, 5, 6], [7, 8, 9]) #=> [[1, 4, 7], [2, 5, 8], [3, 6, 9]]

names = ["Alice", "Bob"]
ages = [20, 25]

names.zip(ages) { |name, age| p "#{name}: #{age}"}
#=> "Alice: 20"
#=> "Bob: 25"
```
