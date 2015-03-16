# コードレイアウト
## インデント
タブを使用。

## 1行に1ステートメント

## switch
`switch`と`|`は揃える

```
switch
| hoge => huga
| hige => hogu
| _ => hega
```

```
result = switch x
         | 'foo' => 'bar'
         | _ => 'piyo'
```

# 命名規則
ダッシュを使用。ただしクラス名はUpperCamelCaseを使用。

`to-string`

`class HogeHuga`

# リテラル
## 文字列
基本的にシングルクォーテーションを使用。

`'poyo'`

`"I'm happy."`

## リスト
`[a, b, c]`

### 文字列のリスト
`<[ pi po pa ]>`

## this
`@`を`this`のエイリアスとして使用

## prototype
`::`を`prototype`と`.prototype`のエイリアスとして使用 

# コンマ
可能な限り使用しない

`[1 2 3]`

`Math.pow 8 4`

# 括弧
可能な限り使用しない

```
JSON.stringify do
  count: 300
  user: 'huga'
```

# 関数呼び出し
引数なしの時は `func!`