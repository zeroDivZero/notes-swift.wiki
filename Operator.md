Operators are functions.

# Override

```swift
func + (left: [Int], right: [Int]) -> [Int] {
    var sum: [Int] = []
    assert(left.count == right.count, "vector of same length only")
    for (k, v) in left.enumerated() {
        sum.append(v + right[k])
    }
    return sum
}
let a = [1, 2] + [3, 4]   // [4, 6] instead of [1, 2, 3, 4]
```

# Custom

## Type

* **Unary** operators involve single target and defined as `postfix` (`i++`) or `prefix` (`++i`).
* **Binary** operators are `infix` because they appear between 2 targets; e.g., `1 + 1`.
* **Ternary** operators operate on 3 targets. In Swift, conditional operator is only ternary operator; e.g., `a ? b : c`.

## `prefix` and `postfix`

```swift
prefix operator ++
postfix operator ++
extension Int {
    static prefix func ++ (i: inout Int) -> Int {
        i += 1
        return i
    }
    
    static postfix func ++ (i: Int) -> Int {
        return i + 1
    }
}

var v = 5
let vv = (++v)++
print(v, vv)   // 6 7
```

## Precedence and Associativity

`infix` operators each belongs to **precedence group**, which specifies precedence and associativity. If not explicitly placed in group, defaults to group with precedence immediately higher than that of ternary operator. In operator declaration, specify precedence group with existing group name after colon.

```swift
infix operator ⊕: AdditionPrecedence
```

For list of existing precedence groups see [Operator Declarations](https://developer.apple.com/documentation/swift/swift_standard_library/operator_declarations).

Or define own group with `precedencegroup`.

```swift
precedencegroup precedence group name {
    higherThan: lower group names
    lowerThan: higher group names
    associativity: associativity
    assignment: assignment
}
```

## Define for Multiple Types

Use generics, protocol, extension.

```swift
protocol Number {
    static func + (l: Self, r: Self) -> Self      // declare '+' operator
}
extension Double: Number {}                       // supported number types must conform to Number
extension Float: Number {}
extension Int: Number {}

infix operator ⊕: AdditionPrecedence
func ⊕<T: Number>(left: [T], right: [T]) -> [T] { // T must conform to Number
    var sum: [T] = []
    assert(left.count == right.count, "vector of same length only")
    for (k, v) in left.enumerated() {
        sum.append(v + right[k])                  // + is defined for all number types already
    }
    return sum
}

let a = [1, 2, 3] ⊕ [10, 11, 12]                  // [11, 13, 15]
```

## Function Chaining / Pipelining

Define pipe operator often seen in FP languages, more readable.

```swift
func incr(_ x: Int) -> Int {
    return x + 1
}

func sqr(_ x: Int) -> Int {
    return x * x
}

precedencegroup ForwardApplication {
    associativity: left
}

infix operator |>: ForwardApplication

func |> <T, U>(value: T, function: ((T) -> U)) -> U {
    return function(value)
}

2 |> incr |> sqr   // 9
```

## Function Composition

A main idea in FP is to use functions as building blocks to compose complex functions. To define composition operator:

```swift
precedencegroup ForwardComposition {
    higherThan: ForwardApplication
    associativity: left
}

infix operator >>>: ForwardComposition

func >>> <T1, T2, T3>(left: @escaping (T1) -> T2, right: @escaping (T2) -> T3) -> ((T1) -> T3) {
    return { t1 in right(left(t1)) }
}

2 |> incr >>> sqr              // 9
let sqThenInc = sqr >>> incr
2 |> sqThenInc >>> String.init // "5"
```
