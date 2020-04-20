NavigationScene support multiple backStack via add a NavigationScene to GroupScene

create a new NavigationScene
```
val navigation = NavigationScene().apply {
            setArguments(
                NavigationSceneOptions(RootScene::class.java)
                    .toBundle()
            )
        }
```

add to your GroupScene