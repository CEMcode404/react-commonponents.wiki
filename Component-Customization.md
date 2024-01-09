# Component Customization

_**Note**_: As of the current state:

**Customization Method:**
The primary approach for customizing the component is by overriding its styling through CSS selectors.

**Avoid Direct Classnames in CSS Selectors:**
It's crucial to refrain from using classnames directly in CSS selectors. The package employs CSS modules, adding hashes to classnames that dynamically change when the CSS file is modified.

**Use Browsers Developer Tools:**
Due to the use of CSS modules, it is recommended to leverage browser developer tools to inspect and identify specific elements. This ensures a precise understanding of the structure.

**Enhanced Customization with className Prop:**
To facilitate targeted styling, the className prop has been introduced. This prop aids in customization by allowing you to specify components without being affected by the dynamic changes in classnames.

Example:

```
import from "review.css"
import { Pagination } from "react-commonponents";

<Pagination maxItemsPerPage={2} className="reviews">
  <p> Lorem ipsum dolor sit, amet consectetur adipisicing elit. Deserunt,sint?</p>
  <p> Lorem ipsum dolor sit, amet consectetur adipisicing elit. Deserunt,sint?</p> 
  <p> Lorem ipsum dolor sit, amet consectetur adipisicing elit. Deserunt,sint?</p>
</Pagination>

// review.css 

// for context, li elements contains the page numbers
.reviews li {
  // change the page numbers background color to red
  background-color: red; 
} 
```

For a comprehensive list of available CSS selectors, you can visit the following website: [W3Schools CSS Selectors Reference](https://www.w3schools.com/cssref/css_selectors.php). This resource serves as a valuable reference for understanding and utilizing various CSS selectors in your stylesheets.

