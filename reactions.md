[Reactions](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/reactions/Reactions.kt) is a main interface for building the response that should be sent back to the user.
It also contains functions for dialogue state managing.
That is why this abstraction has been named `Reactions` - it provides a ways to **react** somehow on the request from the user.

# How to use

Each channel in JAICF creates it's own channel-related [Reactions](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/reactions/Reactions.kt) implementation and provides it through the [ActionContext](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/context/ActionContext.kt) to the action block of the scenario. Once the state is activated, JAICF executes it's action block in context of this object, thus reactions interface becomes available for response building and dialogue state managing. Here is a simple example:

```kotlin
        state("fallback", noContext = true) {
            activators {
                catchAll()
            }

            action {
                reactions.say("I have nothing to say yet...")
                reactions.actions?.run {
                    say("Bye bye!")
                    endConversation()
                }
            }
        }
```

Here you can see how `reactions` is used.
Once a "fallback" state is activated, JAICF executes it's action block.
Reactions instance contains `say` method to send a raw text in the response to the user.

> Channel that received a request and created this `Reactions` is responsive for this function invocation handling.

# Response building methods

Each `Reactions` instance contains functions that help to build a response(s).

### say

`say` method just appends a raw text reply to the response.
There is also `sayRandom` variation of this method that picks a random text to append to response.

### image

`image` method appends an image URL to the response.

_Please note that not every channel supports this type of reply._

### buttons

`buttons` method appends buttons array to the response.

_Please note that not every channel supports this type of reply._

# Channel-related reactions

You can also notice how channel-related reactions can be used.

In the example above there is a _null-safe_ invocation of `reactions.actions?` that works only in case the request was received by _Google Actions_ channel. In this case a channel-related reactions become available - like Actions-related `endConversation` function that finishes the Actions execution on a Google Assistant's side.

> To learn what channel-related functions are available, please look into a corresponding channel's [Reactions](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/reactions/Reactions.kt) implementation. For example there are [ActionsReactions](https://github.com/just-ai/jaicf-kotlin/blob/master/channels/google-actions/src/main/kotlin/com/justai/jaicf/channel/googleactions/ActionsReactions.kt) for Google Actions, [AlexaReactions](https://github.com/just-ai/jaicf-kotlin/blob/master/channels/alexa/src/main/kotlin/com/justai/jaicf/channel/alexa/AlexaReactions.kt) for Alexa and etc.

Also it is important to know that you can extend any channel-related `Reactions` if it doesn't contain methods you need. Because each `Reactions` holds a native response builder - thus you can use it directly.

