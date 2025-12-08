---
title: "Swift6.2 の Inline Array について"
emoji: "🍣"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [swift]
published: false
---

Swift 6.2 で InlineArray が追加されました。
これがどういう機能なのか、フォーマンスにどのように影響するか見ていきたいと思います。

## InlineArray とは
`InlineArray` は Swift6.2 で追加された新しい型です。

簡単に説明すると、 C や Java など他の言語における配列と同じような機能です。

例) Java
```java
int[] array = new int[5]; // 要素数 5 の配列を初期化
```

Swift では以下のように書きます。

```swift
let array: InlineArray<5, Int> = [0, 1, 2, 3, 4]
```

こう見ると元々ある Swift.Array と同じに見えますね。

```swift
let array: [Int] = [0, 1, 2, 3, 4]
```

とても酷似していますが、以下のような違いがあります。

- 配列のサイズを指定できる
- 配列のサイズを変更できない
- Sequence や Collection など、一般的な配列の protocol に準拠していない

### 配列のサイズを指定できる
InlineArray は型の情報として配列のサイズを持っています。

```swift
// `let count: Int` が配列のサイズになる
public struct InlineArray<let count : Int, Element> {
}
```

`let count: Int` という見慣れないジェネリクスのパラメータがありますが、これは「Integer Generic Parameters」 というこれまた Swift6.2 で追加された新機能になります。
Integer Generic Parameters は簡単にいうとジェネリクスで Type(型情報)の代わりに数字を指定することができます。
これによりコンパイル時に配列のサイズ情報を使うことができるようになりました。

使う方法は以下です。

```swift
let array: InlineArray<5, Int> = [0, 1, 2, 3, 4]
```

Swift.Array はサイズが動的であり基本的にユーザーが指定することはないのに対して、 InlineArray はサイズが必須になっています。

### 配列のサイズを変更できない
Swift.Array は要素数を自由に変更できます。

```swift
var array = [0, 1, 2, 3, 4]
array.append(5) // ✅
array.remove(at: 0) // ✅
```

一方、 InlineArray は配列のサイズを変更することができません。

```swift
var array: InlineArray<5, Int> = [0, 1, 2, 3, 4]
array.append(5) // ❌
array.remove(at: 0) // ❌
```

また、 Swift.Array は「とりあえず配列を初期化し、あとで要素を詰める」ことができます。

```swift
// 一旦初期化して
var array: [Int] = []

if condition {
    // もし条件を満たすなら値を入れるみたいなことができる
    array.append(0)
}
```

しかし、 InlineArray は初期化時に引数のサイズ分の初期化をすることを強制されます。

```swift
var array: InlineArray<5, Int> = [] // ❌ そもそもできない
var array2: InlineArray<5, Int> = [0, 0, 0, 0, 0] // サイズ分の要素を埋めるか
var array3: InlineArray<5, Int> = InlineArray(repeating: 0) // 別のイニシャライザを使う必要がある
```

そもそもサイズ未満の値で初期化することはできないので、「条件を満たしたら値を入れる」みたいな使い方は不可能ということになります。

### Sequence や Collection など、一般的な配列の protocol に準拠していない
InlineArray は Sequence や Collection など、一般的に配列が準拠していると嬉しい protocol に準拠していません。

なので以下のような書き方はコンパイルエラーになります。

```swift
var array: InlineArray<5, Int> = [0, 1, 2, 3, 4, 5]

// ❌ Sequence に準拠していないのでできない
for element in array {
    ...
}

// ❌ Collection に準拠していないのでできない
array.distance(from: aIndex, to: bIndex)
```

Sequence に準拠していないので for 文でそのまま使えず map や filter もないですが、一応 indices でループさせることはできます。

```swift
// ✅ indices でループ可能
for index in array.indices {
    let value = array[i]
    ...
}
```

## InlineArray とパフォーマンス
Swift.Array と InlineArray を見てきました。