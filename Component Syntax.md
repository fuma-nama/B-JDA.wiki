The syntax of components had a big change since 5.0.0, you can write cleaner codes with DSL!


## Create a Component instance
For class Components, all built-in components supports using the `..` operator on companion object
<br>
You need to extend `Factory` on companion object to support this for your own Component.
```kotlin
val component = Text..{
    content = "Anything"
}
```
All Class components also supports to create instance with use its constructor.
<br>
Operators is still available

```kotlin
Component()

Component()..{
    name = "Anything"
}

ComponentWithChildren()-{ //the "-" operator supports directly set the children of a component
    embed {
        title = "Hello World"
    }
}
```

For Function Components, it supports the `..` operator
```kotlin
val app = TodoApp..{
    todo = listOf("something")
}
```

## Adding component as a children
In a render function, you can add a children by using the `+` operator.

```kotlin
{
    + YourComponent..{
        name = "Anything"
    }
}
```

All the built-in components provides a function to create and automatically add the component as a children

For example, the Embed component:
```kotlin
{
    embed {
        title = "Hello World"
    }
}
```
It is also same for Function Components
```kotlin
{
    TodoItem { //automatically added as a children
        todos = listOf("something")
    }
}
```

## Passing Component Props
Use `..` and `-` operators to pass props to component

* `..` used for set all props (the lambda must return a children prop)
* `-` only sets the `children` prop

If you invoke the component directly without the `..` operator in render function, it will add the component as a children
```kotlin
val embed = Embed..{}

{
    Embed { //without ".." operator
    }
}
```

You may also use `Component.create(props, children)` for some components
<br>
Same as above, you can directly use `Component(props, children)` in render function to create and add the Component as a children.
```kotlin
val pager = Pager.create({defaultPage = 3}) {
    embed {
        title = "Page 1"
    }
}

{
    Pager({defaultPage = 3}) { //Added as a children
        embed {
            title = "Page 1"
        }
    }
}
```

## Dynamic Component List
For component list, you can wrap it inside a `fragment`
<br>
Or use the `+` operator to add a `Collection<Element?>`

```kotlin
{
    fragment {
        todos.forEach { todo ->
            text(todo)
        }
    }
    
    + todos.map { todo ->
        Text..{
            content = todo
        }
    }
}
```

### Don't Do That
Adding any children in a loop outside of fragment
```kotlin
{
    todos.forEach { todo ->
        text(todo) { //This function will automatically add the component as children
            style = TextStyle.CODE_BLOCK
        }
    }
    
    todos.forEach { todo ->
        + Text..{}
    }
}
```
> Always make sure Dynamic List is inside a fragment

## Condition
To show a component only when the condition is true
```kotlin
{
    //Don't add any children inside of lambda
    on(condition) {
        Embed..{
            title = "Title"
        }
    }
    
    //This function will throw an error if adding multi children in lambda
    `if`(condition) { 
        text("Hello World")
    }
}
```

To show multi component only when the condition is true
<br>
Use `where` or the `Visible` Component
```kotlin
{
    where(condition,
        Embed..{
            title = "Title"
        }
    )
    
    visible(condition) {
        text("Hello World")
        text("Hello World")
    }
}
```