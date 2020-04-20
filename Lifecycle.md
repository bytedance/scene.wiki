## Lifecycle

### Lifecycle method

| Fragment lifecycle | Scene lifecycle                   |
| ------------- | ------------------------------ |
| `onAttach()`      | <s>`onAttach() deprecated`</s>      |
| `onCreate()`   | <s>`onCreate() deprecated`</s>     |
| `onCreateView()`   | `onCreateView()`     |
| `onViewCreated()`   | `onViewCreated()`     |
| `onActivityCreated()`   | `onActivityCreated()`     |
| `onStart()`   | `onStart()`     |
| `onResume()`   | `onResume()`     |
| `onPause()`   | `onPause()`     |
| `onStop()`   | `onStop()`     |
| `onDestroyView()`   | `onDestroyView()`     |
| `onDestroy()`   | <s>`onDestroy() deprecated`</s>     |
| `onDetach()`   | <s>`onDetach() deprecated`</s>     |
| `onSaveInstanceState()`   | `onSaveInstanceState()`     |
| `onViewStateRestored()`   | `onViewStateRestored()`     |

| Fragment lifecycle | GroupScene lifecycle      | Description                   |
| ------------- | ------------------------------ |------------------------------ |
|    | `onPostActivityCreated()`     | all Children Scenes finish onActivityCreated() onPostActivityCreated() |
|    | `onPostStart()`     | all Children Scenes finish onStart() onPostStart() |
|    | `onPostResume()`     | all Children Scenes finish onResume() onPostResume() |


### Activity and Scene
<img src="http://p3.pstatp.com/origin/2e959000968b70d89cbd7" width="400">

### Navigation
<img src="http://p3.pstatp.com/origin/2e94d00096e977b070180" width="400">

### GroupScene
<img src="http://p3.pstatp.com/origin/2e95b00095a78022f84ed" width="400">

## Lifecycle listener