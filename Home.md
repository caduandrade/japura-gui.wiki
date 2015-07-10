Japura-GUI is a collection of Java Swing components.

The project is open source (under the LGPL license).

Feel free to send me your suggestions or feedbacks at cadu@japura.org.

> Downloads at http://search.maven.org/

Maven dependency:
```xml
<dependency>
    <groupId>org.japura</groupId>
    <artifactId>japura-gui</artifactId>
    <version>7.5.2</version>
</dependency>
```

Japura-GUI dependencies:

1. japura-util (7.1.0)
2. miglayout-swing (4.2)

#### News

---

##### 10 July 2015 - Japura-GUI 7.5.2 available

###### CheckComboBox
* BugFix: Not recognizing the look and feel insets. _Thanks to [Manuel Laggner](https://github.com/mlaggner)_

###### DropDownFilteredList
* BugFix: Not working properly inside a JScrollPane.

---

##### 25 June 2015 - Japura-GUI 7.5.1 available

###### DropDownFilteredList
* BugFix: List selection is triggered only to double-click. Changed to simple-click.

---

##### 01 June 2015 - Japura-GUI 7.5.0 available

###### ButtonTextField
* new method: public Cursor getIconCursor()
* keeping the cursor when the ActionListener button is null.

---

##### 20 May 2015 - Japura-GUI 7.4.1 available

###### ToolTipButton

* BugFix: Message background was not transparent on NimbusLookAndFeel. _Thanks to [Trond](https://github.com/tostrem)_

---

##### 14 May 2015 - Japura-GUI 7.4.0 available

###### DropDownFilteredList

* adding DropDownFilteredList.Filter interface to change the filter behavior
* adding DropDownFilteredList.DefaultFilter 
* new methods:
 * public void setFilter(Filter filter)
 * public Filter getFilter()

---

##### 13 April 2015 - Japura-GUI 7.3.0 available

###### DropDownFilteredList
* BugFix: The dialog size was not being calculated correctly. _Thanks to [Luan](https://github.com/lu4nation)_
* removed methods:
 * public void setMaxListWidth(int width)
 * public int getMaxListWidth()
* method changed: _public void setItems(List items)_ to _public void setItems(Collection items)_
* new methods: 
 * _public void setMaxVisibleRowCount(int count)_
 * _public int getMaxVisibleRowCount()_

###### Dialogs
* renamed methods:
 * _setDefaultButtonForDispose(Integer button)_ to _setDefaultButtonForDialogClose(Integer button)_
 * _getDefaultButtonForDispose()_ to _getDefaultButtonForDialogClose()_
* new classes: _DialogBuilder_ and _DefaultDialogBuilder_

---

##### 07 April 2015 - Japura-GUI 7.2.0 available

* DynamicList renamed to DropDownFilteredList

###### DropDownFilteredList

* new method: _setItems(List items)_

---

##### 01 April 2015 - Japura-GUI 7.1.0 available (I'm not fooling you)

###### CheckComboBox
* BugFix: The KeyEvent in processKeyEvent was not propagated to the super class. _Thanks to [Egor Tsinko](https://github.com/etsinko)_
* Adding [Dialogs](https://github.com/caduandrade/japura-gui/wiki/Dialogs): standard and custom dialogs

###### ButtonTextField
* method changed: _addButton(String buttonName, URL icon, ActionListener listener)_ to _addButton(String buttonName, Icon icon, ActionListener listener)_
* method changed: _setFixedIcon(URL fixedIcon)_ to _setFixedIcon(Icon fixedIcon)_

---

##### 12 March 2015 - Japura-GUI 7.0.2 available

###### TitlePanel
* BugFix: layout was not being calculated properly
* BugFix: NullPointerException for null titleComponents parameter
* BugFix: NullPointerException for null icon parameter

---

##### 11 March 2015 - Japura-GUI 7.0.1 available

###### TitleBar
* new method: public String getTitle()

###### TitlePanel
* new methods:
 * public void setTitle(String title)
 * public String getTitle()
 * public void setTitleForeground(Color color)
 * public Color getTitleForeground()
 * public void setTitleBackground(Color color)
 * public void setTitleBackground(Gradient gradient)
 * public Object getTitleBackground()

###### ToolTipButton
 * adding a configurable delay to dispose the hint
 * new constructor to allow to add an extra component in the tooltip
 * BugFix: images were being rendered as disabled

---

##### 10 February 2015 - Japura-GUI 7.0.0 available
* the project has been migrated from SourceForge
* compiled for Java 1.7+