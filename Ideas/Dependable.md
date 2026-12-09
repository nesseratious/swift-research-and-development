# @Dependable

`@Dependable` turns a type’s declared properties into lazy dependencies. The macro generates a nested `Dependency` type and adds `dependency: Dependency = .unimplemented` as the last parameter of the existing initializer. This preserves existing call sites and lets callers supply live expressions in production or fixed values in tests. Use `@DependencyIgnored` for ordinary stored properties.

```swift
@Dependable
final class Feature {
    var isEnabled: Bool
    var retryLimit: Int
    @DependencyIgnored let name: String

    init(name: String) {
        self.name = name
    }
}

let feature = Feature(name: "Checkout", dependency: .init(
    isEnabled: flags.isEnabled,
    retryLimit: 3
))
```

Each parameter of `Dependency.init` is an `@autoclosure @escaping @Sendable () -> Type`. The `Dependency` bundle stores the closures and calls them from its getters. The macro generates a forwarding getter on the feature for each injected property.

```swift
var isEnabled: Bool { self.$dependency.isEnabled }
```

Reading `feature.isEnabled` evaluates `flags.isEnabled` each time, so the feature can see changes after initialization. The escaping provider’s captures must satisfy Swift’s sendability rules.

## Late binding

`Dependency.unimplemented` is a generated dependency bundle whose providers call `fatalError` with the property name when read. If a caller omits the bundle, any read of an injected property before binding traps, including reads from the initializer body.

When the dependency bundle is unavailable at construction, call the generated `inject(_ dependency: Dependency)` method to replace the bundle before reading an injected property.

```swift
let feature = Feature(name: "Checkout")
feature.inject(.init(isEnabled: flags.isEnabled, retryLimit: 3))
```

Swift attached macros can add declarations. Achieving this initializer API will require a generated initializer overload or an explicit hook in the source initializer, since an attached macro cannot rewrite an existing initializer signature.
