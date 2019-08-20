Type that provides collection of all of its values.

```swift
protocol CaseIterable
```

Typically enums without associated values conform to `CaseIterable`. Access collection of all of type's cases, in order declared, with `allCases` property.

```swift
enum CompassDirection: CaseIterable {
    case north, south, east, west
}

print("There are \(CompassDirection.allCases.count) directions:")
print(CompassDirection.allCases
    .map({ "\($0)" })
    .joined(separator: ", "))
```

If using associated value, `allCases` not automatically generated; define it explicitly and provide default value.

```swift
enum Punctuality: CaseIterable {
    case onTime
    case delay(Double)
    
    static var allCases: [Punctuality] = [.onTime, .delay(10.0)]
}
```
