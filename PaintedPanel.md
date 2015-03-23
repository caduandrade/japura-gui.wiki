Panel with multiple backgrounds.

---

##### Example 1

![](images/paintedpanel/example1.png)

```java
    PaintedPanel panel = new PaintedPanel();
    panel.setBorder(BorderFactory.createLineBorder(Color.BLACK, 2));
    panel.addBackground(new Gradient(Gradient.Direction.LEFT_TO_RIGHT,
      Color.white, Color.orange));
    panel.addBackground(new ImageIcon(globeUrl), Anchor.NORTH_EAST);
```