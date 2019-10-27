## Component Communication

### Scope

Parent Scene

```kotlin
scope.register(key, object)
```

Child Scene
```kotlin
scope.getService<T>(key)
```

### Android ViewModel

```java
SceneViewModelProviders.of(Scene).get(Class<T>)
```

### via Object constructor method