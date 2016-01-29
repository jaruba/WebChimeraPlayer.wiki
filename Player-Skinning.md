WebChimera NPAPI Player Themes all come with a UIsettings.qml file, a main.qml file and a components folder. '''If you wish to skin the Player without needing to modify any of the internal code, check out [[.skin()]] in the JavaScript API.'''

<br />
== Basic Settings ==

By modifying the values in UIsettings.qml (typically located at <code>/player/themes/[theme-name]/UIsettings.qml</code>) you can change the color of every element in the player, change the icons from the buttons in the player and fonts used.

The <code>UIsettings.qml</code> variables are loaded with the <code>ui</code> identifier in <code>main.qml</code>.

=== Colors ===

To change the Player Theme colors, all you need to do is change the color hex values from the <code>color</code> variable in UIsettings.qml

=== Fonts ===

To change the theme fonts you need to change <code>iconFont</code> (see Icons), <code>defaultFont</code> and <code>secondaryFont</code> from <code>settings</code> in UIsettings.qml to point to the Font URLs.

=== Icons ===

To change the button icons in the theme, you need to first include a Font Icon Set.

The Sleek Theme (default theme) uses it's own personal Font Icon Set that includes only the icons needed by the theme. If you want different icons, you will need to choose an icon set (you can see a [http://speckyboy.com/2013/12/09/top-50-free-icon-sets-2013/ list here]) or create your own optimized icon set on [http://www.fontello.com/ Fontello]. (Fontello can also convert SVG Files to Font Icons and combine icons from multiple Font Sets)

After finding the icon set you want to use, include it in <code>UIsettings.qml</code> by changing the value from <code>settings.iconFont</code>

And finally, change the <code>icon</code> variables to point to the required font icon codes (all the font codes need to be written with "\u" in front, as mentioned in [http://kdeblog.mageprojects.com/2012/11/20/using-fonts-awesome-in-qml/ this article])

<br />

== Positioning Components ==

main.qml (typically located at <code>/player/themes/[theme-name]/main.qml</code>) is the primary file of the theme, it loads the [[Player QML API Header]] and positions all the components on the screen. When a parameter is set to a component in <code>main.qml</code>, it overwrites the default component's parameters.

<br />

== Modifying Components ==

All themes come bundled with their own custom components (typically located in <code>/player/themes/[theme-name]/components/</code>) that organize the visual side of the player. These components are written in QML and can be edited. (main.qml can overwrite the parameters of these components)

Keep in mind that in order for [[Player QML API]] and [[Player JavaScript API]] to work, you need to keep the id's in the theme components as they are, as many functions from the QML API reference the components by those id's.

The default components are loaded with the <code>Loader.</code> identifier in <code>main.qml</code>.
