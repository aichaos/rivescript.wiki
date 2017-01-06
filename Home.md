Welcome to the **RiveScript Community Wiki!**

This wiki will be a place for the community to share snippets and examples of how to do things in RiveScript.

**Note:** if your example is programming language specific (uses a non-trivial amount of source code in a programming language that isn't RiveScript), you should contribute it as an example to the programming language's GitHub project. See the [rivescript-js examples](https://github.com/aichaos/rivescript-js/tree/master/eg) for example. This wiki should contain mostly pure RiveScript examples.

## Contributing

See [[How to Contribute]] for guidelines on where you should put your update on this wiki.

# Design Patterns

These are universally good tips on how to structure your chatbot's code efficiently. These include programming language example sources for the application side of a RiveScript bot, but their lessons are applicable to all implementations of RiveScript.

* [[Make a Single Shared Bot Instance]] - Instead of writing an app that has to completely load your RiveScript bot from scratch on every request, consider using one shared global instance that can be shared across many requests over the lifetime of the application.
* [[Preserving the Original Message]] - In case you need access to the user's original, untainted message (with capitalizations and symbols left intact), i.e. for use in an object macro.

# Security

If you're loading untrusted RiveScript source code into your bot (for example, you're developing a bot hosting platform where users can upload their own RiveScript sources), there may be some security implications to be aware of:

* [[Disable Object Macros]] - Allowing untrusted users to run arbitrary program code is an obvious security vulnerability. Many of the RiveScript implementations support object macros by default, so learn how to disable them to tighten security.

# RiveScript Snippets

* [[New User Interview]] - Program your bot to ask new users a series of questions (for their name, age, gender, etc.) upon first meeting them.