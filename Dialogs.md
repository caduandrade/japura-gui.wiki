Standard and custom dialogs.

---

## Standard Dialogs examples

### ErrorDialog

##### example 1

![](images/dialogs/error/example1.png)

```java
    // default text buttons
    I18nAdapter.getAdapter().registerHandler(new DefaultGUIHandlerString());

    ErrorDialog.show(title, message);
```

