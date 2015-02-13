ComboBox with CheckBoxes.

---

##### Example 

![](images/checkcombobox/example1a.png)
![](images/checkcombobox/example1b.png)
![](images/checkcombobox/example1c.png)
![](images/checkcombobox/example1d.png)

```java
```

---

##### Example 

![](images/checkcombobox/example2.png)

```java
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