## Open new page
```kotlin
navigationScene?.push(TargetScene::class.java)
```

## Open new page with arguments
```kotlin
val bundle = Bundle()
navigationScene?.push(TargetScene::class.java, bundle)
```

## Open new page for result
### Open
```kotlin
navigationScene?.push(TargetScene::class.java, PushOptions.Builder().setPushResultCallback {

                }.build())
```
### setResult
TargetScene
```kotlin
navigationScene?.setResult(TargetScene.this, "This is result")
```

