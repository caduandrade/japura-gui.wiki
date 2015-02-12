Container with a text field with a DateDocument and button to popup date chooser.

---

##### Example 1

![](images/calendarfield/example1.png)

```java
 DateDocument dd = new DateDocument(Locale.ENGLISH, DateSeparator.SLASH); 
 CalendarField cf = new CalendarField(dd); 
  
 GregorianCalendar gc = new GregorianCalendar(); 
 gc.set(GregorianCalendar.YEAR, 2011); 
 gc.set(GregorianCalendar.MONTH, 0); 
 gc.set(GregorianCalendar.DAY_OF_MONTH, 20); 
 cf.getDateDocument().setDate(gc.getTimeInMillis()); 
```

---

##### Example 2: changing the popup window title

![](images/calendarfield/example2.png)

```java
 DateDocument dd = new DateDocument(Locale.ENGLISH, DateSeparator.SLASH); 
 CalendarField cf = new CalendarField(dd); 
  
 GregorianCalendar gc = new GregorianCalendar(); 
 gc.set(GregorianCalendar.YEAR, 2011); 
 gc.set(GregorianCalendar.MONTH, 0); 
 gc.set(GregorianCalendar.DAY_OF_MONTH, 20); 
 cf.getDateDocument().setDate(gc.getTimeInMillis()); 
  
 cf.setCalendarWindowTitle("..."); 
```

---

##### Example 3: changing the calendar icon

![](images/calendarfield/example3.png)

```java
 URL urlImage = clss.getResource("/resources/images/find.png"); 
  
 DateDocument dd = new DateDocument(Locale.ENGLISH, DateSeparator.SLASH); 
 CalendarField cf = new CalendarField(dd); 
 cf.setCalendarButtonIcon(urlImage); 
  
 GregorianCalendar gc = new GregorianCalendar(); 
 gc.set(GregorianCalendar.YEAR, 2011); 
 gc.set(GregorianCalendar.MONTH, 0); 
 gc.set(GregorianCalendar.DAY_OF_MONTH, 20); 
 cf.getDateDocument().setDate(gc.getTimeInMillis()); 
```

---

##### Example 4: changing the calendar color properties

![](images/calendarfield/example4.png)

```java
 DateDocument dd = new DateDocument(Locale.ENGLISH, DateSeparator.SLASH); 
 CalendarField cf = new CalendarField(dd); 
  
 DefaultPropertiesProvider dpp = new DefaultPropertiesProvider();    
 CalendarProperties cp = dpp.getProperties(); 
 cp.setDayOfMonthForeground(Color.RED); 
 cf.setPropertiesProvider(dpp); 
  
 GregorianCalendar gc = new GregorianCalendar(); 
 gc.set(GregorianCalendar.YEAR, 2011); 
 gc.set(GregorianCalendar.MONTH, 0); 
 gc.set(GregorianCalendar.DAY_OF_MONTH, 20); 
 cf.getDateDocument().setDate(gc.getTimeInMillis()); 
```
