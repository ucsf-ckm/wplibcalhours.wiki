## Markup structure

Opening hours are displayed as a three-column HTML table. 

## CSS hooks

The generated markup provides the following CSS classes on elements that can be targeted for styling.

- The table itself receives the `wplibcalhours` class
- The row containing today's hours receives the `today` class

## Example

Zebra-striped rows, with bold text on today's hours, and the dates shown in the second column italicized.

[[/images/styling_table_example1.png]]


The markup:

```html
<table class="wplibcalhours">
  <thead>
    <tr><th colspan="3">Hours</th></tr>
  </thead>
  <tbody>
    <tr><td>Monday</td><td>Mar 27</td><td>7:45am - 10pm</td></tr>
    <tr><td>Tuesday</td><td>Mar 28</td><td>7:45am - 10pm</td></tr>
    <tr><td>Wednesday</td><td>Mar 29</td><td>7:45am - 10pm</td></tr>
    <tr><td>Thursday</td><td>Mar 30</td><td>7:45am - 10pm</td></tr>
    <tr class="today"><td>Friday</td><td>Mar 31</td><td>closed</td></tr>
    <tr><td>Saturday</td><td>Apr 1</td><td>10am - 6pm</td></tr>
    <tr><td>Sunday</td><td>Apr 2</td><td>12pm - 10pm</td></tr>
  </tbody>
</table>
```

The applied CSS:

```css
.wplibcalhours .today { /* emphasize today's hours */
    font-weight: bolder;
}

.wplibcalhours tbody td:nth-child(2) { /* minor emphasis on date column */
    font-style: italic;
}

.wplibcalhours tbody tr:nth-child(2n+1) { /* zebra striping */
    background: #eee;
}
```
