# @Dependable

`@Dependable` turns a type’s declared properties into lazy dependencies. The macro generates a nested `Dependency` type and an `init(dependency:)`, so callers can supply live expressions in production and fixed values in tests. Use `@DependencyIgnored` for ordinary stored properties.

```swift
@Dependable
final class Feature {
    var isEnabled: Bool
    var retryLimit: Int
    @DependencyIgnored let name = "Checkout"
}

let feature = Feature(dependency: .init(
    isEnabled: flags.isEnabled,
    retryLimit: 3
))
```

Each generated initializer parameter is an `@autoclosure @escaping @Sendable () -> Type`. The `Dependency` bundle stores the closures and calls them from its getters. The macro generates a forwarding getter on the feature for each injected property.

```swift
var isEnabled: Bool { self.$dependency.isEnabled }
```

Reading `feature.isEnabled` evaluates `flags.isEnabled` each time, so the feature can see changes after initialization. The escaping provider’s captures must satisfy Swift’s sendability rules.
