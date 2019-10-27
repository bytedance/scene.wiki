## Basic Operation
### Add

```kotlin
val scene = EmptyScene()
add(R.id.scene_container, scene, "TAG")
```

### Remove

```kotlin
remove(scene)
```

### Hide

```kotlin
hide(scene)
```

### Show

```kotlin
show(scene)
```

### Replace

## Others
find Scene instance via tag
```kotlin
findSceneByTag(tag)
```

find tag via Scene instance
```kotlin
findTagSceneBy(tag)
```

check whether Scene is visible
```kotlin
isShow(scene)
```




