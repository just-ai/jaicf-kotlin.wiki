An action block of the state contains a Kotlin code that will be executed once the state is activated.
Each action block is executed in the context of [ActionContext](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/context/ActionContext.kt) instance.
It contains _request-related_ instances of [BotContext](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/context/BotContext.kt), [ActivatorContext](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/context/ActivatorContext.kt), [BotRequest](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/api/BotRequest.kt) and [Reactions](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/reactions/Reactions.kt).
These objects can be used in the action block to manage the dialogue and build a response.

As a rule [reactions](reactions) interface is used to build a response and change the state of the dialogue.

```kotlin
action {
    reactions.run {
        // Say goodbye in all channels
        say("Okay $break200ms See you latter then! Bye bye!")

        // End conversation in Google Actions channel
        actions?.endConversation()

        // Stop player and end session in Alexa channel
        alexa?.run {
            stopAudioPlayer()
            endSession()
        }
    }
}
```

## Interfaces

There is a list of interfaces that are available in each `action` block:

* [request](request)
* [reactions](reactions)
* [context](context)
* [activator](activator)