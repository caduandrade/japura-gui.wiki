DropDown list filtered from the field's text.

---

##### Example 1

![](images/dropdownfilteredlist/example1.png)

```java
    JTextField field = new JTextField(20);
    new DropDownFilteredList<String>(field, list);
```

---

##### Example 2

![](images/dropdownfilteredlist/example2.png)

```java
    ButtonTextField field = new ButtonTextField(20);
    field.addButton("Find", findIcon, null);
    field.setDropDownVisible(false);

    new DropDownFilteredList<String>(field, list);
```

---

##### Example 3

![](images/dropdownfilteredlist/example3.png)

```java
  public static class Country {
    private final String name;

    public Country(String name) {
      this.name = name;
    }

    public String getName() {
      return name;
    }
  }

...

    JTextField field = new JTextField(20);

    DropDownFilteredList<Country> dd = new DropDownFilteredList(field, list);

    dd.setValueToString(new ValueToString<Country>() {
      @Override
      public String valueToString(Country value) {
        return value.getName();
      }
    });
```