This builder enables the bound state to be activated on any intent that was recognised by any intent activator.

```kotlin
state("state1") {
  activators {
    anyIntent()
  }
  ...
}
```

This activator activates the state if there is no any other activator that can handle the user's request in the current dialogue context, but some intent was recognised.
