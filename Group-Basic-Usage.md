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

```kotlin
val scene = EmptyScene()
replace(R.id.scene_container, scene, "TAG")
```

## Others
find Scene instance via tag
```kotlin
findSceneByTag(tag)
```

find tag via Scene instance
```kotlin
findTagSceneBy(tag)
```

check whether Scene is added
```kotlin
isAdded(scene)
```

check whether Scene is visible
```kotlin
isShow(scene)
```
get child Scene instance list
```java
List<Scene> getSceneList()
```



