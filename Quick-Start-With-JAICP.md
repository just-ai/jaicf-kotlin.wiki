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
1. Copy your API token from Project Settings in JAICP Application Panel and paste it into src/main/conf/jaicp.properties
2. And run `PollingConnection.kt`. At this step your bot will continuously ask JAICP services if there're some new channels or new messages for channels. And, as far as we have created some Chat Widget, it now will be first widget to write to your bot.

![First run](https://i.imgur.com/b5trlLv.gif)
