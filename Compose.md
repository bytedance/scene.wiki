
To use Compose in a Scene, return a [ComposeView](https://developer.android.com/reference/kotlin/androidx/compose/ui/platform/ComposeView) in the onCreateView() lifecycle method of your Scene. ComposeView has a setContent() method where you can provide a composable function.

```kotlin
class NewFeatureScene : Scene() {
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup,
        savedInstanceState: Bundle?
    ): View {
        return ComposeView(requireSceneContext()).apply {
            setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
            setContent {
                NewFeatureScreen()
            }
        }
    }
}
```