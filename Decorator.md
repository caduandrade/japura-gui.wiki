It's a container to decorate a component with an image or another component

---

##### Example 1

![](images/decorator/example1.png)

```java
    JPasswordField passField = new JPasswordField(10);
    Decorator decorator = new Decorator(passField, Anchor.EAST);
    decorator.setMargin(new Insets(0, 0, 0, 20));
    decorator.addDecoration(new ImageIcon(urlKey));
```

---

##### Example 2

![](images/decorator/example2.png)

```java
    JTextField field = new JTextField(11);
    Decorator decorator = new Decorator(field, Anchor.EAST);
    decorator.setMargin(new Insets(0, 0, 0, 7));
    decorator.addDecoration(new ImageIcon(urlChecked));
```

---

##### Example 3

![](images/decorator/example3.png)

```java
    JButton refreshButton = new JButton(new ImageIcon(urlRefresh));
    refreshButton.setPreferredSize(new Dimension(22, 22));

    JButton helpButton = new JButton(new ImageIcon(urlHelp));
    helpButton.setPreferredSize(new Dimension(22, 22));

    JTextArea field = new JTextArea(7, 20);
    JScrollPane sp = new JScrollPane(field);
    Decorator decorator =
      new Decorator(sp, Anchor.NORTH_EAST, Direction.VERTICAL);

    decorator.addDecoration(helpButton);
    decorator.addDecoration(refreshButton);
```

---

##### Example 4

```java
    JTextField field = new JTextField(11);
    Decorator decorator = new Decorator(field, Anchor.EAST);
    decorator.addDecoration("name", new ImageIcon(urlChecked));
    decorator.removeDecoration("name");
```