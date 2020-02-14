# Keyboard and physical Keys #

## Keyboard ##

To display the keyboard in an Android device you can use `love.keyboard.setTextInput(true)` and `love.keyboard.setTextInput(false)` to hide it.

Unfortunately there's [bug in SDL](https://bugzilla.libsdl.org/show_bug.cgi?id=4906) which affects LÖVE for Android where calling `love.keyboard.setTextInput()` and tapping the "Back" navigation button causes the app to terminate.

Every keypressed calls `love.textinput(t)` with Unicode character.

You could use this as in the example below
``` lua
function love.load()
    text = "Type away! -- "
    love.keyboard.setTextInput(true)
end

function love.textinput(t)
    text = text .. t
end

function love.draw()
    love.graphics.printf(text, 0, 0, love.graphics.getWidth())
end
```

You can also pass additional parameters to set the position and size of the onscreen keyboard:

    love.keyboard.setTextInput(enable, x, y, width, height)

_NOTE:_ You should take into account that the orientation of the keyboard is the one specified in the `AndoridManifest.xml` file and can´t be changed from the inside.

## Physical key ##

The physical keys shown in the picture below trigger `love.keypressed` and `love.keyreleased` events.

![keys.jpg](https://bitbucket.org/repo/A8Abzz/images/2303240220-keys.jpg)

The KeyConstants are as follows:

* The **Return** key returns `"escape"`
* The **Menu** key returns `"menu"`
* The **Home** key returns `"home"`
* The **Search** key returns `"search"`

_NOTE:_ This keys are not always physical and sometimes they are shown as part of the GUI (In tablets, and some cellphones), however the **`Menu`** key is not displayed in this GUI, if your game needs this key, try to provide alternatives. The keys that will most likely be available are `home` and `escape`. Issue #48

## Xperia PLAY ##

The Xperia PLAY Smartphone has a Joystick embedded in, however this joystick has it's own API and is not supported by the SDL 2 Joystick module so it wont appear under the `getJoysticks` list.

Some of the buttons may trigger `keypressed` and `keyreleased` events (the Circle button returns `"escape"`) but it may vary depending on the zone.

There are no plans on supporting this joysticks API but anyone interested in doing so might find the needed information [here](http://developer.sonymobile.com/2011/02/13/xperia-play-game-keys/) and [here](http://developer.sonymobile.com/2011/02/13/xperia-play-touch-pad/), and should also read the [SDL Joystick source code](https://github.com/love2d/love-android/blob/b1740eb4b61538a8d91f231ed295efca24a63eaa/love/src/jni/SDL2/src/joystick/android/SDL_sysjoystick.c)
