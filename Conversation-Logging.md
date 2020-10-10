**Conversation Logging feature** allows you to register interactions between user and bot, also bringing option to obfuscate sensitive data. JAICF provides several abstractions and default implementations to solve conversation logging issue.
```kotlin
val templateBot = BotEngine(
    model = MainScenario.model,
    defaultContextManager = contextManager,
    activators = arrayOf(RegexActivator),
    conversationLoggers = arrayOf(
        Slf4jConversationLogger(),
        JaicpConversationLogger(accessToken)
    )
)
```

### How does it work? 
Once JAICF Bot received a `BotRequest`, we create a `LoggingContext` internal object, which accumulates information about request input, selected activation (state and activation context) and reactions. When request processing is finished, we ask all conversation loggers to do log.

```kotlin
val reactionsLogger = object : ConversationLogger(logObfuscators = emptyList()) {
    override fun doLog(loggingContext: LoggingContext) {
        println("Our reactions are: ${loggingContext.reactions}")
    }
}
```
Here we can see several interesting abstractions: **reaction**, **conversation logger** and **log obfuscator**. Let's dive into them.

## Reaction
A reaction object is a result of performing channel reaction. For example, when user say `"Hello"` to bot, and we have a state with intent `Hello` in scenario, bot will react with a reply `Hello there!`. A `SayReaction` with text and reacted state will be created and stored in `LoggingContext`.
```kotlin
state("Hello") {
    activators {
        intent("/start")
    }
    action {
        reactions.say("Hello there!") // Creates SayReaction and stores it in LoggingContext.
    }
}
```

We provide a set of default reactions in core module, but we cannot cover all of them. Many channels create unique reactions, applicable only to this channel, therefore `BotChannel` **implementation is responsible for creating and registering non-default reactions in** `LoggingContext`.


## ConversationLogger
It's the main abstraction for an object, registering interactions between user and bot. Implementations of this abstraction should override only single method `doLog`, having `LoggingContext` as argument, containing necessary information about processing user input.
```kotlin
val historyTellingLogger = object : ConversationLogger(logObfuscators = emptyList()) {
    override fun doLog(loggingContext: LoggingContext) {
        println("""
            So... We were resting in state ${loggingContext.firstState}, then someone asked us "${loggingContext.input}.
            We decided to let ${loggingContext.activationContext?.activation?.state} handle this query,
            and it all messed up and we reacted like ${loggingContext.reactions}.
        """.trimIndent())
    }
}
```

`ConversationLogger` expects list of log obfuscators as a property. Log obfuscators will be chain called to obfuscate `LoggingContext` before `doLog` method is called, thus `doLog` method will always receive obfuscated `LoggingContext`.


## ConversationLogObfuscator
This abstraction allows you to hide sensitive data before it's logged into some storage.
```kotlin
val numberObfuscator = object : ConversationLogObfuscator {
    override fun obfuscateInput(loggingContext: LoggingContext) = loggingContext.input.map { char ->
        if (char.isDigit()) '*'
        else char
    }.joinToString("")
}
```

Once request is processed and all reactions are created, we can obfuscate `BotRequest input` and `Reactions`. 

## What next?
You may take a look at `Slf4jConversationLogger` or `JaicpConversationLogger` implementations before creating a new custom one, or use existing ones.

There is also a built-in implementation of `ConversationLogObfuscator` for [CAILA NLU](https://github.com/just-ai/jaicf-kotlin/tree/master/activators/caila) - `CailaNamedEntityObfuscator` that either hides all found entities in request, or hides only entities from list given.