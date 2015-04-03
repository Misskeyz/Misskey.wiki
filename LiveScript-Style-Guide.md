# 使用禁止
* `class`
* `return`
* `break`
* `continue`
* `while`
* `until`
* `case`
* `otherwise`
* `.for-each`
* `.map`
* `.reduce`
* `JSON.parse`
* `JSON.stringify`

# コードレイアウト
1行に1ステートメント

## インデント
タブを使用

## switch
### `switch`と`|`は揃える

```ls
switch
| hoge => huga
| hige => hogu
| _ => hega
```

### `=`や`->`の直後は`switch`を省略
```ls
C = (n, r) ->
  | r == 0 => 1
  | r == 1 => n
  | n == r => 1
  | (n / 2) < r => C n, n - r
  | _ => product [n - r + 1 to n] / product [1 to r]
```

```ls
result = | x == 'foo' => 'bar'
         | _ => 'piyo'
```

## if
### `if`と`then`と`else`は揃える
```ls
if hoge
then foo
else bar
```

## 複数行のときは`then`を省略
```ls
if hoge
  foo
  faa
else
  bar
  bir
```
# 命名規則
## 基本的にダッシュを使用
```ls
my-page = 'hoge'
```

## クラス名はUpperCamelCaseを使用
```ls
hoge-huga = new HogeHuga
```

## 何かを取得してくる関数
同期的な関数なら`get-xxx-xxx`、非同期的な関数なら`fetch-xxx-xxx`

# this
`@`を`this`の代わりに使用

# nullチェック
`hoge?`を`hoge != null`の代わりに、`!hoge?`を`hoge == null`の代わりに使用。
自動でundefinedチェックも行ってくれます。

# リテラル
## 文字列
### 基本的にシングルクォーテーションを使用
```ls
'We love you.'
```

```ls
"I'm happy."
```

### 単語にはバックスラッシュを使用
```ls
$ \h1 .find \img .add-class \hoge
```

### Interpolation
```ls
user-name = 'sakurako'
"hello, #user-name" #=> hello, sakurako
"hello, #{user-name}-himawari" #=> hello, sakurako-himawari
"That's cool #{1 + 1}" #=> That's cool 2
```

## リスト
```ls
[a, b, c]
```

### 文字列のリスト
```ls
<[ pi po pa ]>
```

## オブジェクト
```ls
poyo: 20
piyo:
  payo: 42
  peyo: 7
```

## 真理値
`yes``no`、`on``off` の方が分かりやすい場合はそれらを使用(`true`, `false` のエイリアス)
```ls
is-required = yes
user.is-suspended = no

server.compless = on
server.minify = off
```

# コンマ
可能な限り使用しない

```ls
[1 2 3]
```

```ls
Math.pow 8 4
```

# 括弧
可能な限り使用しない

```ls
JSON.stringify do
  count: 300
  user: 'huga'
```

# 関数呼び出し
引数なしの時は`!`を使用

```ls
func!
```

# 型注釈
コメントの型注釈の読み方(書き方)。
型注釈を書いたほうが読みやすくなりそうであれば書きましょう。

## 基本型
* `Boolean`
* `Number`
* `String`
* `Function`
* `List`
* `Object`
* `Undefined`

## その他
* `a -> b` - 引数の型が `a`, 戻り値の型が `b` である関数。ただし `->` は右結合。
* `[a]` - 要素の型が `a` であるリスト
* `[a, b]` - 1つ目の要素の型が `a`, 2つ目の要素の型が `b` であるリスト
* `{a: b}` - キーが `a`, 値の型が `b` であるオブジェクト
* `(a | b)` - `a` または `b` である値
* `Maybe a` = `(a | Undefined)`
* `Promise a` - 結果の型が `a` であるPromiseオブジェクト