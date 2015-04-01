Standard and custom dialogs.

## Standard Dialogs

### ErrorDialog

##### Example 1

![](images/dialogs/error/example1.png)

```java
    // default text of the buttons
    I18nAdapter.getAdapter().registerHandler(new DefaultGUIHandlerString());

    ErrorDialog.show(title, message);
```

### InformationDialog

##### Example 1

![](images/dialogs/information/example1.png)

```java
    // default text of the buttons
    I18nAdapter.getAdapter().registerHandler(new DefaultGUIHandlerString());

    InformationDialog.show(title, message);
```

---

##### Example 2: adding more components and messages

![](images/dialogs/information/example2.png)

```java
    // default text of the buttons
    I18nAdapter.getAdapter().registerHandler(new DefaultGUIHandlerString());

    InformationDialog dialog = new InformationDialog(title, message);
    dialog.addContent(new LabelSeparator("Details"));
    dialog.addMessageBlock(detailedMessage);
    dialog.show();
```

---

##### Example 3: changing the default text of the buttons.

![](images/dialogs/information/example3.png)

```java
    I18nAdapter.getAdapter().registerHandler(new HandlerString() {

      private HandlerString handlerString = new DefaultGUIHandlerString();

      @Override
      public String getString(String key) {
        if (key == null) {
          return null;
        }
        if (GUIStringKeys.YES.getKey().equals(key)) {
          return "Confirm";
        }
        if (GUIStringKeys.NO.getKey().equals(key)) {
          return "Cancel";
        }
        if (GUIStringKeys.CLOSE.getKey().equals(key)) {
          return "OK";
        }

        return handlerString.getString(key);
      }
    });

    InformationDialog.show(title, message);
```

---

##### Example 4: changing the dialog icons

![](images/dialogs/information/example4.png)

```java
    String title = "Buy";
    String message = "Thank you for purchasing";

    InformationDialog dialog = new InformationDialog(title, message);

    dialog.setButtonText("OK");
    dialog.setDialogIcon(new ImageIcon(dialogIconURL));
    dialog.setMessageIcon(new ImageIcon(messageIconURL));

    dialog.show();
```

---

##### Example 5: changing the default icons

```java
    // changing the default icons for all dialogs
    InformationDialog.setDefaultDialogIcon(new ImageIcon(dialogIconURL));
    InformationDialog.setDefaultMessageIcon(new ImageIcon(messageIconURL));

    InformationDialog.show(title, message);
```

---

##### Example 6: action after the dialog dispose

```java
    InformationDialog dialog = new InformationDialog(title, message);
    dialog.addButtonAction(new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
        System.out.println("action!");
      }
    });
    dialog.show();
```

### WarningDialog

##### Example 1

![](images/dialogs/warning/example1.png)

```java
   // default text of the buttons
    I18nAdapter.getAdapter().registerHandler(new DefaultGUIHandlerString());

    WarningDialog.show(title, message);
```

---

##### Example 2: removing the dialog icon

![](images/dialogs/warning/example2.png)

```java
    // default text of the buttons
    I18nAdapter.getAdapter().registerHandler(new DefaultGUIHandlerString());

    WarningDialog dialog = new WarningDialog(title, message);
    dialog.setMessageIcon(null);
    dialog.show();
```

### QuestionDialog

##### Example 1

![](images/dialogs/question/example1.png)

```java
    // default text of the buttons
    I18nAdapter.getAdapter().registerHandler(new DefaultGUIHandlerString());

    QuestionDialog.show(title, message);
```

---

##### Example 2: input dialog

![](images/dialogs/question/example2.png)

```java
    String title = "Rename";
    String message = "Enter the name";
    final QuestionDialog dialog = new QuestionDialog(title, message);

    final JTextField field = new JTextField();
    field.addKeyListener(new KeyAdapter() {
      @Override
      public void keyTyped(KeyEvent e) {
        boolean empty = (field.getText().length() == 0);
        dialog.setButtonEnabled(QuestionButton.YES, !empty);
      }
    });
    dialog.addContent(field);

    dialog.setButtonText(QuestionButton.NO, "Cancel");

    dialog.setButtonText(QuestionButton.YES, "Confirm");
    dialog.setButtonEnabled(QuestionButton.YES, false);

    boolean result = dialog.show();
    String text = field.getText();
    System.out.println(result);
    System.out.println(text);
```

## Custom Dialogs

##### Example 1: custom dialog from scratch

![](images/dialogs/custom/example1.png)

```java
    CustomDialog dialog = new CustomDialog(title, message);

    int button1Index = dialog.addButton("button 1");
    int button2Index = dialog.addButton("button 2");

    dialog.addContent(new LabelSeparator("separator"));
    dialog.addContent(new JCheckBox("checkbox"));
    dialog.addMessageBlock("second message block");

    dialog.addButtonAction(button1Index, new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
        System.out.println("action 1");
      }
    });
    dialog.addButtonAction(button2Index, new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
        System.out.println("action 2");
      }
    });

    dialog.setDialogIcon(new ImageIcon(url));
    dialog.setMessageIcon(new ImageIcon(url));

    Integer result = dialog.show();
    System.out.println(result);
```

---

##### Example 2: setting the button for dialog dispose

```java
    String title = DialogTexts.TITLE;
    String message = DialogTexts.MESSAGE;

    CustomDialog dialog = new CustomDialog(title, message);

    int button1Index = dialog.addButton("button 1");
    dialog.addButton("button 2");

    dialog.setDefaultButtonForDispose(button1Index);

    Integer result = dialog.show();
    System.out.println(result);
```

