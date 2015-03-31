Container with buttons for a JTextField.

![](images/buttontextfield/buttontextfield_1.png)

Accepts: 
1. any JTextField component
2. drop down button area
3. drop down icon
4. button icon

![](images/buttontextfield/buttontextfield_2.png)

---

##### Example 1: fixed button icon

![](images/buttontextfield/example1a.png)

![](images/buttontextfield/example1b.png)

![](images/buttontextfield/example1c.png)

```java
    ActionListener actionListener = new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
        // action
      }
    };

    ButtonTextField field = new ButtonTextField(10);
    field.addButton("Increase", sortIncreaseIcon, actionListener);
    field.addButton("Decrease", sortDecreaseIcon, actionListener);
    field.setFixedIcon(findIcon);

    field.addButtonTextFieldListener(new ButtonTextFieldListener() {
      @Override
      public void buttonChanged(ButtonTextFieldEvent event) {
        System.out.println(event.getOldButtonName() + " "
          + event.getNewButtonName());
      }
    });
```

---

##### Example 2 

![](images/buttontextfield/example2a.png)

![](images/buttontextfield/example2b.png)

![](images/buttontextfield/example2c.png)

```java
    ActionListener actionListener = new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
        // action
      }
    };

    ButtonTextField field = new ButtonTextField(10);
    field.addButton("Increase", sortIncreaseIcon, actionListener);
    field.addButton("Decrease", sortDecreaseIcon, actionListener);
    field.setSelectedDropDownIconVisible(false);
```

---

##### Example 3: single button

![](images/buttontextfield/example3.png)

```java
    ActionListener actionListener = new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
        // action
      }
    };

    ButtonTextField field = new ButtonTextField(10);
    field.addButton("Find", findIcon, actionListener);
    field.setDropDownVisible(false);  
```

---

##### Example 4: container for another JTextField component

![](images/buttontextfield/example4.png)

```java
    ActionListener actionListener = new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
        // action
      }
    };

    JPasswordField pf = new JPasswordField(10);
    ButtonTextField field = new ButtonTextField(pf);
    field.addButton("Login", keyIcon, actionListener);
    field.setDropDownVisible(false);  
```
