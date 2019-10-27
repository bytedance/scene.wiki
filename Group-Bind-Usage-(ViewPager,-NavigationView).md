## GroupSceneUIUtility

### ViewPager
```kotlin
GroupSceneUIUtility.setupWithViewPager
```
#### ScenePageAdapter
```java
ScenePageAdapter scenePageAdapter = new ScenePageAdapter(groupScene) {

            @Override
            public int getCount() {
                return children.size();
            }

            @Override
            public UserVisibleHintGroupScene getItem(int position) {
                return children.get(position);
            }
        };
        viewPager.setAdapter(scenePageAdapter);
```

### NavigationView
```kotlin
GroupSceneUIUtility.setupWithBottomNavigationView
```
### BottomNavigationView
```kotlin
GroupSceneUIUtility.setupWithBottomNavigationView
```