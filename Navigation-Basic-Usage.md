## Open new page
```kotlin
navigationScene?.push(TargetScene::class.java)
```

## Open new page with arguments
```kotlin
val bundle = Bundle()
navigationScene?.push(TargetScene::class.java, bundle)
```