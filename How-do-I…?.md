This page is a collection of questions that have come from engineers or testers.

Its organization is organic at the moment, until more questions are asked and answered.


# Modelling UI

## How do I model a screen that I can go to and come back to where I started.

The screen is available from multiple places, so I can't hard code the graph.

### Solution: use `backAction`

In the screen that is able to be accessed from multiple places, you can define a gesture that will return the app to where it was called.

```swift
screenState.backAction = {
   // for example
   app.navigationBars.element(boundBy: 0).buttons.element(boundBy: 0).tap()
}
```

### Discussion

The navigator maintains a back stack of places you've been, and how to return there. These `backAction`s are dynamically added and removed from the routing graph, so are available for normal `goto` commands.

You can also use the `back` method to route the navigator back to the originating screen.

```swift
navigator.back()
```

Since "back" might be a relatively widespread concept in your app's navigation, it may be worth defining a few, for re-use, for example:

```swift
let navigationControllerBackAction = {
    app.navigationBars.element(boundBy: 0).buttons.element(boundBy: 0).tap()
}

let dismissContextMenuAction = {
    app.coordinate(withNormalizedOffset: CGVector(dx: 0.5, dy: 0.25)).tap()
}

let cancelBackAction = {
    if isTablet {
        // There is no Cancel option in iPad.
        app.otherElements["PopoverDismissRegion"].tap()
    } else {
        app.buttons["PhotonMenu.close"].tap()
    }
}
```

## How do I model a menu?

The menu options may lead to other screens, which the user can navigate back to this screen. When the user returns from those screens, the navigator doesn't got back through the menu.

### Solution: use `dismissOnUse`

```swift
screenState.dismissOnUse = true
```

Setting `dismissOnUse` to `true` ensures when a menu option is taken and goes to a different screen the navigator will not expect to see the menu when it backs out of the new screen.

### Discussion

`dismissOnUse` tells the navigator not to add this screen to the back stack; thus you can use it for more than just menus: modal dialogs, search fields.

`dismissOnUse` also applies to screen actions that the navigator can take from the menu, for example: if an app's menu has an option to toggle a flag, and implicitly dismiss the menu.

```swift
map.addScreenState(AppMenu) { screenState in 
     screenState.dismissOnUse = true
     screenState.tap(app.tables.cells["menu-Settings"], to: SettingsScreen)
     screenState.tap(app.tables.cells["menu-ToggleGuidanceComputer"], forAction: Action.ToggleGuidanceComputer) { userState in
         userState.guidanceComputerEnabled = !userState.guidanceComputerEnabled
     }
}
```

## How do I model switches within a menu?

The menu has options as before, but the toggles no longer dismiss the menu.

### Solution: Use `transitionTo:` in the toggle action.

```swift
map.addScreenState(AppMenu) { screenState in 
     screenState.dismissOnUse = true
     screenState.tap(app.tables.cells["menu-Settings"], to: SettingsScreen)
     screenState.tap(app.tables.cells["menu-ToggleGuidanceComputer"], 
        forAction: Action.ToggleGuidanceComputer, 
        transitionTo: AppMenu) { userState in
         userState.guidanceComputerEnabled = !userState.guidanceComputerEnabled
     }
}
```

### Discussion

Screen actions, by default return to the screen state that they were launched from. If that screen state was `dismissOnUse = true`, then the navigator assumes the app went back to the screen state _that_ was launched from.

To override this behaviour, the action can leave the navigator in the a screen state different to the default. 

In this case, then: we tell it that the app will be in the menu after we've toggled the guidance computer.

