BJDA also has some Utilities to create Message, Embed, Action Row, Buttons and more.
<br>
It can give you a better quality of code.

## Embed
```kotlin
embed(
    title = "Title",
    author = author(
        name = "MONEY"
    )
)
```

## Action Row
```kotlin
Row(
    Button.primary(
        id = "__todo-create",
        label = "Add Todo"
    )
)
```

## Message
```kotlin
message {
    content("Hello World")
}

event.reply {
    content("Do you sure?")
    
    embed(
        title = "Delete the Item",
        color = Color.RED
    )
    
    row(
        Button.danger(
            label = "Delete"
        )
    )
}.queue()
```