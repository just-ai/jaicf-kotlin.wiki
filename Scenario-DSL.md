JAICF enables developer to create conversational dialogues in a declarative manner using a proprietary DSL.
This chapter describes in details how to use this DSL to build context-aware scenarios for chatbots and voice assistants.

# DSL usage example

Here is an [example of JAICF scenario](https://github.com/just-ai/jaicf-kotlin/blob/master/examples/game-clock/src/main/kotlin/com/justai/jaicf/examples/gameclock/scenario/MainScenario.kt) that can be used during this guide to learn how dialogue scenario's components work.

# Scenario declaration

Each scenario is a usual Kotlin [object](https://kotlinlang.org/docs/reference/object-declarations.html) or [class](https://kotlinlang.org/docs/reference/classes.html) that can have any constructor you wish.
Scenario class or object must be inherited from JAICF **Scenario** class.
It contains builder functions that allow to create dialogue scenario using JAICF DSL.

```kotlin
object MainScenario : Scenario(
    dependencies = listOf(GameSetupScenario, GameLoopScenario)
) {
 ...
}
```

## Scenario dependencies

Each scenario may declare a list of dependent scenarios that will be appended to the current scenario model by JAICF automatically. This list should be passed to the **Scenario** constructor as showed above.
This is useful if your scenario actually depends from other scenarios - known as _sub-scenarios_ - that could be invoked from the current one.

## init

All scenario building logic should be placed into _init_ block of your scenario class.

# States

Each scenario contains at least one **state**.
State describes a particular state of the dialogue with JAICF agent.
This enables you to build context-aware scenarios once inner state cannot be activated before it's parent state is activated.

> Learn more about states [here](state)

# Activators

Each state can be activated by some **activator**.
This means that state's **action** block will be invoked by JAICF once the state is activated.

Activators try to handle user's request and find a corresponding state of scenario.

```kotlin
        state("launch") {
            activators {
                event(AlexaEvent.LAUNCH)
                intent(DialogflowIntent.WELCOME)
            }
        }     
```

Here you can see that _launch_ state will be activated once the user says something that can be recognised by Alexa or Dialogflow as Alexa's LAUNCH event or Dialogflow's WELCOME intent.

You can also use `globalActivators` function to define activators that can activate an inner state from anywhere.

```kotlin
state("root") {
    ...
    state("inner") {
        globalActivators {
            intent("Some global intent name")
        }
    }
}
```

> Learn more about activators here.

# Action

An action block of the state contains a Kotlin code that should be executed once the state is activated.
Each action block is executed in the context of [ActionContext](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/context/ActionContext.kt) instance.
It contains _request-related_ instances of [BotContext](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/context/BotContext.kt), [ActivatorContext](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/context/ActivatorContext.kt), [BotRequest](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/api/BotRequest.kt) and [Reactions](https://github.com/just-ai/jaicf-kotlin/blob/master/core/src/main/kotlin/com/justai/jaicf/reactions/Reactions.kt).
These objects can be used in the action block to manage the dialogue and build a response.

As a rule `reactions` object is used to build a response and change the state of the dialogue.

```kotlin
            action {
                reactions.run {
                    say("Okay $break200ms See you latter then! Bye bye!")

                    actions?.endConversation()
                    alexa?.run {
                        stopAudioPlayer()
                        endSession()
                    }

                }
            }
```

> Learn more about reactions here.

