WebChimera NPAPI Player uses glyphicons in a custom made font file in order to add icons to the buttons in the toolbar.

<br />
== 1. Adding a Custom Icon ==

In order to add a custom button it will also need it's own icon.

To create an icon first go to [http://fontelo.com/ Fontello]. Fontello is a great tool to create font icon packs.

Here you can add an icon from the most famous icon packs that can be found online, but if you still need a specific icon that cannot be found in the Fontello icon list, then you can also convert a svg file to a font icon on the same page.

After selecting your new icon, go to the '''Customize Codes''' tab and write down the code that is related to your icon (ie: <code>U+E800</code>), this is important as we will require this later on.

Now select a name for your font pack and click '''Download webfont''', extract the archive and move your ".ttf" file from the <code>/font</code> folder to <code>/player/themes/sleek/fonts</code> from your WebChimera Player developer kit package.

<br />

== 2. Adding your Font Pack to WebChimera Player ==

Now it's time to add this font and our new button to WebChimera Player.

First '''open''' this file <code>/player/themes/sleek/components/Fonts.qml</code> with any code/text editor and add this code to the end of the file before the last <code>}</code>:

<source lang="javascript">
FontLoader {
    id: glyphs2
    source: ""
}
Timer {
    interval: 0; running:  glyphs2.source != "" ? glyphs2.status == FontLoader.Ready ? true : false : false; repeat: false
    onTriggered: { settings.glyphsLoaded2 = true; }
}
</source>

at the '''top of the same file''', where the properties are declared, also add:

<source lang="javascript">property alias customIcons: glyphs2</source>

<br />
Now '''open''' <code>/player/themes/sleek/main.qml</code> and change these lines:

<source lang="javascript">
Loader.Fonts {
    id: fonts
    icons.source: ui.settings.iconFont
    defaultFont.source: ui.settings.defaultFont
    secondaryFont.source: ui.settings.secondaryFont
}
</source>

to these lines:

<source lang="javascript">
Loader.Fonts {
    id: fonts
    icons.source: ui.settings.iconFont
    customIcons.source: "fonts/[my-new-font].ttf"
    defaultFont.source: ui.settings.defaultFont
    secondaryFont.source: ui.settings.secondaryFont
}
</source>

''Please remember to change <code>[my-new-font]</code> to your new ".ttf" file's name.''

<br />
'''Open''' <code>/player/core/Settings.qml</code> and add this line to the property declarations:

<source lang="javascript">property var glyphsLoaded2: false;</source>

<br />
''This step will only be needed once, to add more icons later, simply go to Fontello, add more icons to your old icon pack then replace the ".ttf" file without changing anything in QML anymore.''

<br />

== 3. Adding the Button Component ==

Now we will use the new icon from our icon pack (that we have created in step 1) and use it for a new button.

First '''make a copy''' of <code>/player/themes/sleek/components/ToolbarButton.qml</code> and '''call it''' <code>/player/themes/sleek/components/CustomButton.qml</code>.

Now '''open''' <code>CustomButton.qml</code> and change this line:

<source lang="javascript">font.family: fonts.icons.name</source>

to this:

<source lang="javascript">font.family: fonts.customIcons.name</source>

<br />

== 3. Adding the Component to the Toolbar ==

Now open <code>/player/themes/sleek/main.qml</code> and look at <code>Loader.ToolbarLeft</code> and <code>Loader.ToolbarRight</code>. Depending on where you want your new button to be placed, you will need to chose in which component to place it in.

Each button from <code>Loader.ToolbarLeft</code> and <code>Loader.ToolbarRight</code> is composed of 2 components: <code>Loader.ToolbarButton</code> and <code>Loader.ToolbarBorder</code>.

<code>Loader.ToolbarBorder</code> is only the 1px border next to the button, this component is on the right for buttons that are placed on the left side and on the left for buttons placed on the right side.

As we have created a new button component, we will instead use <code>Loader.CustomButton</code> and <code>Loader.ToolbarBorder</code>.

<br />
=== Left Side of the Toolbar ===

After finding the perfect place for your new button in <code>Loader.ToolbarLeft</code>, simply add this code:

<source lang="javascript">
Loader.ToolbarButton {
	id: myCustomButton
	icon: settings.glyphsLoaded2 ? "[icon-code]" : ""
	iconSize: fullscreen ? 17 : 16
	visible: true
	glow: ui.settings.buttonGlow
	onButtonClicked: {
		// what your button does
	}
}
Loader.ToolbarBorder {
	color: ui.colors.toolbar.border
	anchors.left: myCustomButton.right
	visible: myCustomButton.visible ? borderVisible : false
}
</source>

<br />

=== Right Side of the Toolbar ===

After finding the perfect place for your new button in <code>Loader.ToolbarRight</code>, simply add this code:

<source lang="javascript">
Loader.ToolbarBorder {
	color: ui.colors.toolbar.border
	visible: myCustomButton.visible ? borderVisible : false
}
Loader.ToolbarButton {
	id: myCustomButton
	icon: settings.glyphsLoaded2 ? "[icon-code]" : ""
	iconSize: fullscreen ? 17 : 16
	anchors.right: [next-button-id].left
	anchors.rightMargin: 1
	visible: true
	glow: ui.settings.buttonGlow
	onButtonClicked: {
		// what your button does
	}
}
</source>

An additional step is needed only for the buttons situated on the right side of the toolbar. Please notice the <code>[next-button-id]</code>, this needs to be changed to the id of the next button after the one you added. (ie: subButton, playlistButton, fullscreenButton) Also the previous button before the one that you added (if there is any) will need the value of <code>anchors.right</code> changed to <code>myCustomButton.left</code>.

<br />

=== Final Settings ===

In the above examples you will need to change <code>[icon-code]</code> to the code that you have written down from Fontello in step 1. If your icon's code was <code>U+E800</code> then the icon code that you will need to add here will be: <code>\ue800</code>

Now from the code above, also look at this line:

<source lang="javascript">
iconSize: fullscreen ? 17 : 16
</source>

In this case, the icon's size is 17 when the player is in fullscreen, and 16 if not. Remember to change these values to those that work best with your icon's size, as the icon's sizes vary, this will most likely need to be edited in order for your icon to look correctly.

Now your button should be working and visible in the player. But what does your button do?

The line marked with:

<source lang="javascript">
// what your button does
</source>

can be changed to whatever JavaScript you want. Yes! JavaScript is accepted! Still, this is in the QML environment, and you might want your button to activate a function from the normal HTML page's JavaScript.

This is possible of course and very simple to implement. From the code above, just change this line:

<source lang="javascript">
// what your button does
</source>

to this line:

<source lang="javascript">
fireQmlMessage("[custom-button-clicked]");
</source>

<br />
Now go to your html page, and use:

<source lang="javascript">
wjs("#webchimera").onMessage(function(message) {
    if (message == "[custom-button-clicked]") {
        // what your button does
    }
});
</source>

<br />
'''And now your New Toolbar Button is triggered in your HTML file's JavaScript!'''
