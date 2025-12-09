---
title: "[Swift]Predicate を使って Swift の式を SQL のクエリに変換する"
emoji: "🍣"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [swift]
published: true
---

この記事は [Swift Advent Calendar](https://qiita.com/advent-calendar/2025/swift) 10日目の記事です。

## 概要
SwiftData ではデータベースから値を絞り込む条件を `#Predicate` を使って表現できます。

```swift
let messagePredicate = #Predicate<Message> { message in
    message.length < 100 && message.sender == "Jeremy"
}
let descriptor = FetchDescriptor(predicate: messagePredicate)
let jeremyMessages = try modelContext.fetch(descriptor)
```

これにより型チェックによる安全性を享受しながらデータベースから値を取得できます。

自作の SQLite ラッパーを作っていたらこの機能が欲しくなって実装方法を調べたのでここにメモしておきます。

## Predicate とは？
`Predicate` は Swift で検索やフィルタリングのために入力値をテストする際に利用できる型です。
これだけだとなんのこっちゃですが、 この型は `#Predicate` マクロと一緒に使うととても強力になります。

例を見ていきましょう。
SQL で WHERE 句を書いていく場合、 Swift だと普通文字列になるのでタイポや構文エラーなどに弱いです。

```sql
SELECT (length, sender) FROM message WHERE length < "100" AND sendr == "Jeremy"
```

ここまで露骨だと気づきやすいですが、この SQL のクエリがどんどん長くなっていた場合、間違いなく書くことはどんどん困難になっていきます。

そこで、 `#Predicate` の出番です！

テーブルと対応するオブジェクトを定義しておき、それと `#Predicate` を使うことで型チェックを行いつつ機械的に SQL のクエリを作成することができます。

```swift
struct Message {
    let length: Int
    let sender: String
}

let messagePredicate = #Predicate<Message> { message in
    message.length < "100" // 💥 ビルドエラー！: Int と String の比較になっている
    && 
    message.sendr == "Jeremy" // 💥 ビルドエラー！: Message に sendr プロパティは存在しない
}
```

では次に自分の手で実装する方法を見ていきましょう。

## Predicate で Swift の式を SQL のクエリに変換する
Predicate を使う方法はいくつかありそうですが、そのうちの1つは PredicateExpression に[書いてあります](https://developer.apple.com/documentation/foundation/predicateexpression)。

つまり変換メソッドを備えた protocol を定義して、自分で PredicateExpressions.XXX に定義していけば良さそうですね！
今回は SQL のクエリに変換したいので以下のような形になりそうです。

```swift
protocol QueryPredicateExpression {
    var query: String { get }
}

extension Predicate {
    var query: String? {
        guard let expression = expression as? QueryPredicateExpression else {
            return nil
        }

        return expression.query
    }
}

// #Predicate 内で == を変換したい場合
extension PredicateExpressions.Equal: QueryPredicateExpression where LHS: QueryPredicateExpression, RHS: QueryPredicateExpression {
    var query: String {
        "\(lhs.query) = \(rhs.query)"
    }
}
```

このように対応したい式に対して定義した `QueryPredicateExpression` を適合させていくことで、変換することが可能になります。
例では Swift では `==` で表現される値が等価かの式を、 SQL のクエリに合わせた `=` という文字列にしています。

この調子で全ての PredicateExpressions.XXX を適合させていくことで、 Swift の式を SQL のクエリに変換できそうですね！
なお現在定義されている PredicateExpressions の一覧は下記になります。

- PredicateExpressions.Arithmetic
- PredicateExpressions.ClosedRange
- PredicateExpressions.CollectionContainsCollection
- PredicateExpressions.CollectionIndexSubscript
- PredicateExpressions.CollectionRangeSubscript
- PredicateExpressions.Comparison
- PredicateExpressions.Conditional
- PredicateExpressions.ConditionalCast
- PredicateExpressions.Conjunction
- PredicateExpressions.DictionaryKeyDefaultValueSubscript
- PredicateExpressions.DictionaryKeySubscript
- PredicateExpressions.Disjunction
- PredicateExpressions.Equal
- PredicateExpressions.ExpressionEvaluate
- PredicateExpressions.Filter
- PredicateExpressions.FloatDivision
- PredicateExpressions.ForceCast
- PredicateExpressions.ForcedUnwrap
- PredicateExpressions.IntDivision
- PredicateExpressions.IntRemainder
- PredicateExpressions.KeyPath
- PredicateExpressions.Negation
- PredicateExpressions.NilCoalesce
- PredicateExpressions.NilLiteral
- PredicateExpressions.NotEqual
- PredicateExpressions.OptionalFlatMap
- PredicateExpressions.PredicateEvaluate
- PredicateExpressions.Range
- PredicateExpressions.RangeExpressionContains
- PredicateExpressions.SequenceAllSatisfy
- PredicateExpressions.SequenceContains
- PredicateExpressions.SequenceContainsWhere
- PredicateExpressions.SequenceMaximum
- PredicateExpressions.SequenceMinimum
- PredicateExpressions.SequenceStartsWith
- PredicateExpressions.StringCaseInsensitiveCompare
- PredicateExpressions.StringContainsRegex
- PredicateExpressions.StringLocalizedCompare
- PredicateExpressions.StringLocalizedStandardContains
- PredicateExpressions.TypeCheck
- PredicateExpressions.UnaryMinus
- PredicateExpressions.Value
- PredicateExpressions.Variable

道のりは長いですが地道に対応していきましょう 😇

## 注意点
### KeyPath の変換
```swift
#Predicate { message in message.length < 100 }
```

の式は以下のような型に変換されます(PredicateExpressions は省略されています)。

```swift
Comparison<KeyPath<Variable<Message>, Int>, Value<Int>>
```

つまり `message.length` という式は `KeyPath<Variable<Message>, Int>` という型で表現されます。
これを SQL のクエリに変換するために `PredicateExpressions.KeyPah` を `QueryPredicateExpression` に適合していきたいのです、が、

なんと `message.length` の `.length` 部分は `Swift.KeyPath` (よく \.dismiss とかで出てくるやつ)で表現されており、そして直接的にこの `Swift.KeyPath` から `length` という文字を取り出す方法は Swift6.2 現在 **ありません** 。

じゃあ SwiftData はどうやってんねんとなりますが、おそらくリフレクションとかを使っているのではないでしょうか(自信ない)。
Swift.KeyPath 自体には length プロパティの情報を持っているはずなのでこねくり回せば取得できそうです。

しかし、こねくり回すのも大変なので、一旦 `PredicateExpressions.KeyPath` は下記のように実装しました。

```swift
extension PredicateExpressions.KeyPath: QueryPredicateExpression where Root: QueryPredicateExpression {
  var query: String {
    switch kind {
    // array.count
    case .collectionCount:
      return "LENGTH(\(root.query))"
    ...
    .none:
      // Swift.KeyPath を String(describing:) に渡すと
      // "\Root.property" みたいな文字列になる。
      let keyPath = String(describing: keyPath)
        .dropFirst()
        .split(separator: ".")
        .last
        .map(String.init) ?? ""
      // ルートが Variable(今回の場合だと `#Predicate<Message> { message in ... }` の message 変数のこと)の場合はプロパティ名だけ返す。
      // 引数はテーブルになるはずで、 SQL のクエリでは取得対象のテーブルのカラムにアクセスする際はテーブル名はいらないはずなので(たぶん)
      if let _ = root as? PredicateExpressions.Variable<Root.Output> {
        return keyPath
      }
      return "\(root.query).\(keyPath)"
    }
  }
}
```

かなり強引であり `String(describing: keyPath)` の結果が変われば破綻するデンジャラスコードですが、現状これしかないので妥協です。
`String(describing: keyPath)` の結果が変わらないか、 Swift.KeyPath から取得できるようになることを祈っています。

### 一部関数やプロパティの取得方法が違う
実は上の実装例でもちらっと見えているのですが、一部の関数やプロパティの取得方法が違います。
例えば以下のような Predicate は、

```swift
#Predicate { message in message.sender.count == 1 }
```
以下のような型になります。
```swift
Equal<KeyPath<KeyPath<Variable<Message>, String>, Int>, Value<Int>>
```

`KeyPath<KeyPath<Variable<Message>, String>, Int>` が `message.sender.count` に対応しているなら同じように String(describing:) で取ればいいんだ！と思って `sender.count` 部分を文字列にすると下記のようになります。

```swift
\String.<computed 0x000000038015b620 (Int)>
```

はい、急にぶっ壊れた感じになりましたね。
実は Predicate は一部のプロパティが特殊扱いされています。
Array や String の count, first, last, isEmpty を判別するには `PredicateExpressions.KeyPath` の `kind` プロパティを見る必要があります。

```swift
switch kind {
case .collectionCount:
  "LENGTH(\(root.query))"
case .collectionIsEmpty:
  "LENGTH(\(root.query)) = 0"
case .collectionFirst, .bidirectionalCollectionLast:
  fatalError("面倒なので一旦未サポート")
case .none:
  ...
}
```

また、 Optional<Wrapped> についてくる `.flatMap` も、 `PredicateExpressions.OptionalFlatMap` という固有の型になるので注意が必要えです。
(ちなみに、 `Optional<Wrapped>.map` はそもそもサポートされていないらしく、コンパイルエラーになります)

## 完成形(未完成)
ということで Predicate をいろいろ見ていきましたが、一旦主要なものに絞って仮で実装したのがこちら。

```swift
protocol QueryPredicateExpression: PredicateExpression {
  var query: String { get }
}

extension PredicateExpressions.Equal: QueryPredicateExpression where LHS: QueryPredicateExpression, RHS: QueryPredicateExpression {
  var query: String {
    "\(lhs.query) = \(rhs.query)"
  }
}

extension PredicateExpressions.NotEqual: QueryPredicateExpression where LHS: QueryPredicateExpression, RHS: QueryPredicateExpression {
  var query: String {
    "\(lhs.query) != \(rhs.query)"
  }
}

extension PredicateExpressions.Conjunction: QueryPredicateExpression where LHS: QueryPredicateExpression, RHS: QueryPredicateExpression {
  var query: String {
    "(\(lhs.query)) AND (\(rhs.query))"
  }
}

extension PredicateExpressions.Disjunction: QueryPredicateExpression where LHS: QueryPredicateExpression, RHS: QueryPredicateExpression {
  var query: String {
    "(\(lhs.query)) OR (\(rhs.query))"
  }
}

extension PredicateExpressions.Comparison: QueryPredicateExpression where LHS: QueryPredicateExpression, RHS: QueryPredicateExpression {
  var query: String {
    let op = switch op {
    case .greaterThan: ">"
    case .greaterThanOrEqual: ">="
    case .lessThan: "<"
    case .lessThanOrEqual: "<="
    @unknown default:
      ""
    }

    return "\(lhs.query) \(op) \(rhs.query)"
  }
}

extension PredicateExpressions.KeyPath: QueryPredicateExpression where Root: QueryPredicateExpression {
  var query: String {
    switch kind {
    case .collectionCount:
      return "LENGTH(\(root.query))"
    case .bidirectionalCollectionLast, .collectionFirst:
      return "\(root.query).last"
    case .collectionIsEmpty:
      return "LENGTH(\(root.query)) = 0"
    case .none:
      let keyPath = String(describing: keyPath)
        .dropFirst()
        .split(separator: ".")
        .last
        .map(String.init) ?? ""
      if let _ = root as? PredicateExpressions.Variable<Root.Output> {
        return keyPath
      }
      return "\(root.query).\(keyPath)"
    @unknown default:
      fatalError("Unknown key path kind: \(kind, default: "nil")")
    }
  }
}

extension PredicateExpressions.NilCoalesce: QueryPredicateExpression where LHS: QueryPredicateExpression, RHS: QueryPredicateExpression {
  var query: String {
    "COALESCE(\(lhs.query), \(rhs.query))"
  }
}

extension PredicateExpressions.UnaryMinus: QueryPredicateExpression where Wrapped: QueryPredicateExpression {
  var query: String {
    "-\(wrapped)"
  }
}

extension PredicateExpressions.Variable: QueryPredicateExpression {
  var query: String {
    String(describing: self.key)
  }
}

extension PredicateExpressions.Value: QueryPredicateExpression {
  var query: String {
    "?"
  }
}

extension Predicate {
  var query: String {
    guard let query = expression as? any QueryPredicateExpression else {
      return "<nil>"
    }

    return query.query
  }
}
```
冒頭で出てきた Predicate を使ってみます。

```swift
struct Message {
    let length: Int
    let sender: String
}

let messagePredicate = #Predicate<Message> { message in
    message.length < 100 && message.sendr == "Jeremy"
}

print(messagePredicate.query)
```

このコードの実行結果がこちら。

```sql
(length < ?) AND (sender = ?)
```

statement を使う予定なので外から渡される値は ? にしています。
また、 ? に対応する値(100, "Jeremy")も別途取得が可能です。

いい感じではないでしょうか？

## まとめ
Predicate(および #Predicate) を使って Swift の式を SQL のクエリに変換してみました。
`PredicateExpressions.XXX` に対応するところは力技感がありますが、これにより Swift の型チェックの恩恵を受けながら SQL のクエリを構築できます。
なかなか面白い機能であり、個人的に好きなので他にも応用できないか検討したいところですね。
