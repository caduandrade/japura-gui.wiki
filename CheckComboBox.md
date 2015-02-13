ComboBox with CheckBoxes.

---

##### Example 1

![](images/checkcombobox/example1a.png)

![](images/checkcombobox/example1b.png)

![](images/checkcombobox/example1c.png)

![](images/checkcombobox/example1d.png)

```java
 List<String> colors = Colors.getColors(); 
  
 CheckComboBox ccb = new CheckComboBox(); 
 ccb.setTextFor(CheckComboBox.NONE, "* any item selected *"); 
 ccb.setTextFor(CheckComboBox.MULTIPLE, "* multiple items *"); 
 ccb.setTextFor(CheckComboBox.ALL, "* all selected *"); 
  
 ListCheckModel model = ccb.getModel(); 
 for (String color : colors) { 
   model.addElement(color); 
 } 
```

---

##### Example 2: disabling items

![](images/checkcombobox/example2.png)

```java
 List<String> countries = Country.getCountries(); 
  
 CheckComboBox ccb = new CheckComboBox(); 
  
 ListCheckModel model = ccb.getModel(); 
 for (String country : countries) { 
   model.addElement(country); 
 } 
  
 model.addLock("Australia"); 
```

---

##### Example 

![](images/checkcombobox/example3.png)

```java
```

---

##### Example 

![](images/checkcombobox/example4.png)

```java
```

---

##### Example 

![](images/checkcombobox/example5.png)

```java
```

---

##### Example 

![](images/checkcombobox/example6.png)

```java
```

---

##### Example 

![](images/checkcombobox/example7.png)

```java
```

---

##### Example 

![](images/checkcombobox/example8.png)

```java
```

---

##### Example 9: internationalization

You can change the default button labels replacing the handler internationalization

```java
    I18nAdapter.getAdapter().registerHandler(new DefaultGUIHandlerString() {
      @Override
      public String getString(String key) {
        if (key.equals(GUIStringKeys.SELECT_ALL.getKey())) {
          return "[ SELECT ALL ]";
        }
        else if (key.equals(GUIStringKeys.DESELECT_ALL.getKey())) {
          return "[ DESELECT ALL ]";
        }
        else if (key.equals(GUIStringKeys.SELECT_DESELECT_ALL.getKey())) {
          return "[ SELECT / DESELECT ALL ]";
        }
        return super.getString(key);
      }
    });
```