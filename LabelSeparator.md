It is a label with a line separator.

Accepts customization for the following items:

* Text alignment
* Line renderer
* Line width

---

##### Example 1

![](images/labelseparator/example1.png)

```java
    LabelSeparator separator1 = new LabelSeparator("separator 1");

    LabelSeparator separator2 = new LabelSeparator("separator 2");
    separator2.setForeground(Color.BLUE);

    LabelSeparator separator3 = new LabelSeparator("separator 3");
    separator3.setLineRenderer(new ColoredHorizontalLine(Color.BLUE, 1));

    LabelSeparator separator4 = new LabelSeparator("separator 4");
    separator4.setLineRenderer(new ColoredHorizontalLine(Color.BLUE, 3));

    LabelSeparator separator5 = new LabelSeparator("separator 5");
    separator5.setSeparatorGap(20);

    LabelSeparator separator6 = new LabelSeparator("separator 6");
    separator6.setLeftSeparatorWidth(0);

    LabelSeparator separator7 = new LabelSeparator("separator 7");
    separator7.setLeftSeparatorWidth(0);
    separator7.setSeparatorGap(20);

    LabelSeparator separator8 = new LabelSeparator("separator 8");
    separator8.setAlign(LabelSeparator.Align.RIGHT);
    separator8.setRightSeparatorWidth(50);
```