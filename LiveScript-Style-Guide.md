# 使用禁止
* `class`
* `return`
* `break`
* `continue`
* `while`
* `until`
* `case`
* `otherwise`

# コードレイアウト
1行に1ステートメント

## インデント
*タブ*を使用。

## switch
`switch`と`|`は揃える

```ls
switch
| hoge => huga
| hige => hogu
| _ => hega
```

```ls
result = | x == 'foo' => 'bar'
         | _ => 'piyo'
```

`=`や`->`の直後は`switch`を省略

```ls
C = (n, r) ->
  | r == 0 => 1
  | r == 1 => n
  | n == r => 1
  | (n / 2) < r => C n, n - r
  | _ => product [n - r + 1 to n] / product [1 to r]
```

# 命名規則
ダッシュを使用。ただしクラス名は**UpperCamelCase**を使用。

```ls
my-page = 'hoge'
```

```ls
hoge-huga = new HogeHuga
```

# this
`@`を`this`の代わりに使用。

# nullチェック
`hoge?`を`hoge != null`の代わりに、`!hoge?`を`hoge == null`の代わりに使用。
自動で*undefined*チェックも行ってくれます。

# リテラル
## 文字列
基本的にシングルクォーテーションを使用。ただし単語にはバックスラッシュを使用。

```ls
'We love you.'
```

```ls
"I'm happy."
```

```ls
$ \h1 .find \img .add-class \hoge
```

```ls
user-name = 'sakurako'

"hello, #user-name" # -> hello, sakurako

"hello, #{user-name}himawari" # -> hello, sakurakohimawari

"That's cool #{1 + 1}" # -> That's cool 2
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
yes, no の方が分かりやすい場合はそれらを使用(true, false のエイリアス)
```ls
is-required = yes
user.is-suspended = no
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