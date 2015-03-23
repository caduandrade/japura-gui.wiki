Label to be used as a button.

---

##### Example 1

![](images/linklabel/example1.png)

```java
    LinkLabel linkLabel = new LinkLabel();
    linkLabel.setText("Click on me");

    linkLabel.addActionListener(new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
        System.out.println("Thank you!");
      }
    });
```