It is painful to real-time update messages in multiplayer game

Now you can write it clearly with hooks or manually update
## You have two ways:
- ### Auto update (For updating multi messages realtime)

  it will update listened hooks when ui is updated
  <br>
  <br>
  If you are replying to an Interaction event, You should use `state.update(event)`

  Therefore, it will reply to the event when updating UI Hooks.
  <br>
  Otherwise, the event won't be replied
  ```kotlin
  //reply and listen
  ui.reply(event) {
    ui.listen(it)
  }
  
  //update state
  state.update(event) {
    name = "Hello World"
  }
  ```
  Notice that if you directly call `state.update` without the `event` parameter, ui will not be updated

  You must reply to the ui manually
- ### Half-Auto update:
  To half-auto update state, use `state.update {..}` instead of `state.update(event) {..}`

  You can call `ui.updateHooks` or `ui.editAndUpdate` manually to update hooks
  <br>
  <br>
  Make sure you are calling `ui.editAndUpdate(event)` when you are replying to an event,

  it is equal to `state.update(event)`
  ```kotlin
  //reply and listen
  ui.reply(event) {
    ui.listen(it)
  }
  
  //update state
  player update {
      score++
  }
  
  ui.editAndUpdate(event)
  ```
- ### Manually Update (For event handlers)

  When you wanted to update state only without updating hooks

  you can easily use `ui.edit` or `ui.reply` from the component

  ```kotlin
  private val onAddItem = ButtonClick { event ->
    state update "Hello World" //don't pass the event parameter
  
    ui.edit(event)
  }
  ```
  
If You don't want to update anything, you can just use `event.deferEdit().queue()`