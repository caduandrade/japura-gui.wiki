It is a image button to show a tooltip message.

The message appears with the mouse click or mouse over.

---

##### Example 1

![](images/tooltipbutton/example1.png)

```java
    Icon icon = new ImageIcon(url);
    String text = "Visit Japura project at http://www.japura.org";
    ToolTipButton toolTipButton = new ToolTipButton(icon, text);
```

---

##### Example 2: extra component

![](images/tooltipbutton/example2.png)

```java
    Icon icon = new ImageIcon(url);
    String text = "Visit Japura project at http://www.japura.org";

    JButton button = new JButton("Click me!");

    JPanel panel = new JPanel();
    panel.setLayout(new FlowLayout(FlowLayout.RIGHT));
    panel.setOpaque(false);
    panel.add(new JLabel("my button:"));
    panel.add(button);

    final ToolTipButton toolTipButton =
      new ToolTipButton(icon, null, text, panel,
        ToolTipButton.ToolTipButtonAnchor.SOUTH);

    button.addActionListener(new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
        toolTipButton.disposeTooltip();
      }
    });
```
