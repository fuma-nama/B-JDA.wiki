Same as many others frameworks, BJDA provides a Built-in Module to register and listen commands.

Application command Utilities are inside the SuperCommandModule.

## Slash Commands
There are two usage, Original method or Idiomatic method

### Original Method

Override the SuperCommand class
```kotlin
class TestCommand : SuperCommand(name = "test", description = "Test this command") {
    override val run: CommandHandler = {
        event.reply("Hello World").queue()
    }
}
```

**Adding an option**
```kotlin
val input = text("content", "The text to reply")
        .optional()
```
Note: Options are null-safe

**Example**
```kotlin
class TestCommand : SuperCommand(name = "test", description = "Test this command") {
    val input = text("content", "The text to reply")
        .optional { "default" }

    override val run: CommandHandler = {
        event.reply(input()).queue()
    }
}
```
### Idiomatic method
Use the `command` method

```kotlin
val TestCommand = command(name = "test", "Test this command") {
    val input = text("content", "The text to reply") {
        choices(
            "Hello World" to "Hello"
        )
        
        optional { "Hello" }
    }
    
    execute {
        event.reply(input()).queue()
    }
}
```

The Usage is similar to the Original Method
> ### Tips
> If you declare the command at top-level, <br> 
> You must be careful of the initialization order
 
## User and Message Commands
You can override `SuperUserContext` or `SuperSuperContext`
```kotlin
class TestCommand : SuperUserContext(name = "test") {
    override fun run(event: UserContextInteractionEvent) {
        event.reply("Hello World").queue()
    }
}
```

Or use the Idiomatic method
```kotlin
val TestCommand = userCommand(name = "test") {
    execute { event ->
        event.reply("Hello World").queue()
    }
}
```

Application Commands already supports localization.

