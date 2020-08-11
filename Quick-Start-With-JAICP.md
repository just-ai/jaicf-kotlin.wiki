This tutorial will tell you about how to create your first bot with integration in JAICP.

# A little about JAICP
Just AI Conversational Platform, or, to put it simply, **JAICP**, can provide a lot of features for developers to efficiently create reliable conversational applications. And main of these features are:
1. CAILA NLU Provider - easy-to-use classifiers, named entity recognition, pattern language, log labeling;
2. Telephony integrations - incoming telephony channel and automated outgoing calls api;
3. Huge amount of supported API and channel integrations: Salesforce, MS Azure, Dialogflow, Slack, Facebook, WeChat and many-many more to a total amount of 30+ integrations;
4. Private cloud hosting for JAICF bots;
5. Automated dialogs statistics and logs;
6. ...and many other cool features!

# 1. Create first project in [JAICP Application Panel](https://app.jaicp.com/)
Let's create first project with polling connection. Polling connection is great for debugging, because it doesn't require exposed HTTP URL.

![Create first project in JAICP](https://i.imgur.com/5r35CCv.gif)

# 2. Create your first channel in [JAICP Application Panel](https://app.jaicp.com/)
Let's create a chat widget. This channel is great for debugging, and it also can be customized and deployed to your website.

![Create first channel](https://i.imgur.com/wsfuFoh.gif)

# 3. Create a new project with code
To create a new project you have to have some appropriate IDE installed. We recommend to use [IntelliJ IDEA](https://www.jetbrains.com/idea/) due its native support of [Kotlin language](https://kotlinlang.org/).

![Template project](https://i.imgur.com/HiaFI3A.png)

Create a new project using **File > New > Project from version Control** from the menu.
Paste this template's URL [jaicf-jaicp-caila-template](https://github.com/just-ai/jaicf-jaicp-caila-template) and click **Clone**.

# 4. And the last steps. Run it! 
1. Copy your API token from Project Settings in JAICP Application Panel and paste it into `src/main/conf/jaicp.properties`
2. And run `PollingConnection.kt`. At this step your bot will continuously ask JAICP services if there're some new channels or new messages for channels. And, as far as we have created some Chat Widget, it now will be first widget to write to your bot.

![First run](https://i.imgur.com/Ivc1QQb.png)

# Dive into code
Sweeping through code we can find connectors, configuration data classes and scenario 

## Connectors
JAICP Provides two ways of how to connect your bot to infrastructure - PolingConnection and WebhookConnection.

### Polling
Polling connection is a way of connection, when your application continuously queries infrastructure if there are some new requests to process,
and then send responses. Example of connection is provided in [jaicf-jaicp-caila-template](https://github.com/just-ai/jaicf-jaicp-caila-template).
```kotlin
fun main() {
    JaicpPollingConnector(
        templateBot,
        accessToken,
        channels = listOf(
            ChatApiChannel,
            ChatWidgetChannel,
            TelephonyChannel,
            TelegramChannel,
            ActionsFulfillment.ActionsFulfillmentSDK
        )
    ).runBlocking()
}
```

The best about polling connection is that it does not require **exposed HTTP URL**. And if you work with channels, like **Facebook**, which require constant webhook connection, you can create Facebook channel in **JAICP Application Panel**, set webhook URL to JAICP, and poll requests by your bot. _No ngrok or hosting required to debug your application._ 

This is default way of connection when you create your project in JAICP Application Panel.

### Webhook
Webhook connection for JAICP is good old webhook from your application to infrastructure. You can establish connection using exposed HTTP URL using services like [ngrok](https://ngrok.com) or [localhost.run](https://localhost.run). 
Select webhook connection type in JAICP Application Panel and paste acquired link.

![Setting Webhook](https://i.imgur.com/sy4xngr.png)

## Configurations and CAILA NLU

Using CAILA NLU in scenario requires developer to add CailaIntentActivator. Here's the way to create it.
```kotlin
val cailaNLUSettings = CailaNLUSettings(
    accessToken = accessToken, // jaicp access token from JAICP Application Panel
    confidenceThreshold = 0.2 // threshold for intent recognition
)
val templateBot = BotEngine(
    model = MainScenario.model,
    defaultContextManager = contextManager,
    activators = arrayOf(
        CailaIntentActivator.Factory(cailaNLUSettings),
        RegexActivator,
        CatchAllActivator
    )
)
```

After creating project from template, you will have several basic intents, which you can edit or test in test widget.
![CailaIntents](https://i.imgur.com/5V7yvB7.png)

[jaicf-jaicp-caila-template](https://github.com/just-ai/jaicf-jaicp-caila-template) has some declared states to reply whenever intent is activated. 
```kotlin
state("Hello") {
    activators {
        intent("Hello")
    }

    action {
        reactions.say("Hi there!")
    }
}
```
You can add new intents in JAICP Application Panel, then train project classifier and use it in your bot. Intent activation threshold can be customized with parameters of `CailaNLUSettings` class.

# Where to go next

In this quick start guide you've learned how to create a new JAICF project with JAICP integration and simple dialogue scenario, there are so many things to learn about framework itself, like:
* [cross-platform support](Channels)
* [managing a dialogue state](Scenario-DSL)
* [automatic testing](Testing)
* and much more

And more things you can do with JAICP:

* [cross-platform support](Channels)
* [managing a dialogue state](Scenario-DSL)
* [automatic testing](Testing)
* and much more

To dive into the JAICF, we recommend to go next through the [Introduction section](Introduction) and check for [some JAICF project examples](https://github.com/just-ai/jaicf-kotlin/tree/master/examples).
