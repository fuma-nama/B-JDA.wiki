# Getting Started
B-JDA provides high level API for creating a modern Discord Bot
You will learn to create a todo bot in this tutorial.

## Declare Commands
First, we have to register our slash commands.

Notice that since the order of initialization, We cannot directly use:
<br>
`val createTodo = command(name = "create", description = "Create a Todo List")`

You have to wrap it in a function
```kotlin
val TodoCommands = SuperCommandGroup.create(
    "todo", "Todo Commands",
    createTodo()
)

fun createTodo() = command(name = "create", description = "Create a Todo List") {
    execute {
        val ui = UI(
            TodoApp {},
        )

        ui.reply(event) {

            ui.listen(it)
        }
    }
}
```
Notice that the UI will listen to the hook in above code,
where replied message is attached to the UI.

## Get a JDA instance
Create a main function and install required modules

The UIEventModule is used to listen UI events.
```kotlin
fun main() {
    val jda = JDABuilder.createDefault("OTA3OTU1NzgxOTcyOTE4Mjgz.G8ctQK.U3WWQ2VpIeIMnXq5eO6SLhree8fUAW0xHwNy6w")
        .build()
        .awaitReady()

    BJDA.create(jda) {
        install(
            SuperCommandModule(
                TodoCommands, //The command group we had created
            ),
            UIEventModule(),
        )
    }
}
```
## Write our Component
Now our commands are ready, we can start to create our component!


Declare component and Set up the component state
```kotlin
val TodoExample = component {
    val todos = useState(arrayListOf<String>());

    {}
}
```
Add event listeners
```kotlin
val TodoExample = component {
    val todos = useState(arrayListOf<String>());

    val onSubmit by onSubmit { event ->

        todos.update(event) {
            this += event.value("todo")
        }
    }

    val onAddTodo by onClick { event ->

        event.replyModal(AddTodoModal.create(onSubmit))
            .queue()
    };

    {}
}
```

Create the AddTodo Modal
```kotlin
val AddTodoModal = modal(
    title = "Add Todo",
    Row(
        input(
            id = "todo",
            label = "Todo",
            placeholder = "Your todo context here"
        )
    )
)
```

Finally, adding children to the component
```kotlin
val TodoExample = component {
    val todos = useState(arrayListOf<String>());

    val onSubmit by onSubmit { event ->

        todos.update(event) {
            this += event.value("todo")
        }
    }

    val onAddTodo by onClick { event ->

        event.replyModal(AddTodoModal.create(onSubmit))
            .queue()
    };

    {
        + Content("**Todo List**")

        + todos.mapIndexed { i, text ->
            Text()..{
                key = i
                content = text
                type = TextType.CODE_BLOCK
            }
        }

        + Row(
            Button.primary(
                id = onAddTodo,
                label = "Add Todo"
            )
        )
    }
}
```

Now, try to execute the program. You should get below result:

[[https://i.ibb.co/nfddT3X/example-1.gif|alt=octocat]]

### More?
Above example will cause memory leak since listeners will never be destroyed.

You must destroy the ui to avoid memory leak, we recommend using some cache library.
<br>
For example: Caffeine, Ehcache, or implement your own management system.