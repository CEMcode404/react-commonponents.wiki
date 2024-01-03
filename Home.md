Welcome to the react-commonponents wiki!



| Components    | Properties            | Description                                                   | 
| ------------- | --------------------- |----------------------------------------------------------------------|
| Carousel      |                       |allows you to a display a selection of rotating elements/images       |
|               | blurEdges             |blur the edges of the carousel if true                                |
|               | direction             |set the direction of the carousel to either RIGHT or LEFT             |
|               | gap                   |set the amount of space between the child elements                    |
|               | speed                 |set the scroll animation speed                                        |
|               | width                 |set the width of the carousel                                         |
|               |                       |                                                                      |
| Dialog        |                       |an enhanced version of the dialog element                             |
|               | backDropClickCallBack |callback that triggers on backdrop click (usually use to close dialog)|
|               | isOpen                |open the dialog if true                                               |
|               | onClick               |triggers when clicking the dialog                                     |
|               |                       |                                                                      |
| Dropdown      |                       |a container use to toggle element to hidden                           |
|               | className             |assign class to dropdown                                              |
|               | isHidden              |hide dropdown children if true                                        |
|               | minHeight             |set minimum height                                                    |
|               | transitionSpeed       |set the animation speed                                               |
|               |                       |                                                                      |
| ImageViewer   |                       |open a dialog showing a list of images one by one                     |
|               | className             |assigns class                                                         |
|               | crossOrigin           |set the images cross origin value                                     |
|               | imgSrcs               |set the array of image sources to be displayed                        |
|               | isOpen                |opens the ImageViewer if true                                         |
|               | onClose               |triggers after the close button is click                              |
|               |                       |                                                                      |
| InView        |                       |a component version of the intersection observer                      |
|               | children              |a function containing two parameters, 'inView' which is a boolean that is true if the InView component is intersecting with the root element and 'entry' which contains the native IntersectionObserverEntry|
|               | className             |assigns a class                                                       |
|               | root                  |The element that is used as the viewport for checking visibility of the target. Must be the ancestor of the target. Defaults to the browser viewport if not specified or if null.                          |
|               | rootMargin            |Margin around the root. Can have values similar to the CSS [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) property, e.g. "10px 20px 30px 40px" (top, right, bottom, left). The values can be percentages. This set of values serves to grow or shrink each side of the root element's bounding box before computing intersections. Defaults to all zeros.                                                                                         |
|               | threshold             |Either a single number or an array of numbers which indicate at what percentage of the target's visibility the observer's callback should be executed. If you only want to detect when visibility passes the 50% mark, you can use a value of 0.5. If you want the callback to run every time visibility passes another 25%, you would specify the array [0, 0.25, 0.5, 0.75, 1]. The default is 0 (meaning as soon as even one pixel is visible, the callback will be run). A value of 1.0 means that the threshold isn't considered passed until every pixel is visible.                                                                |
|               |                                                                                              |
| Pagination    |                       |create pagination for children elements pass to it                    |
|               | activeColor           |set the background color of the current page number                   |
|               | className             |assigns a class|
|               | insertFooterElement   |inserts an element in between the children and the page numbers which persist across all the pages|
|               | maxItemsPerPage       |set the maximum no of child elements per page (minimum is 1).         |
|               | noOfPageVisible       |set the number of page numbers visible (minimum is 3)                 |
|               |                       |                                                                      |
| SearchBar     |                       |search bar that allows you to display an array of items               |
|               | className             |assigns a class                                                       |
|               | disabled              |disable the search bar if true                                        |
|               | formatFunc            |           |
|               | findIconColor         |sets the color of the find icon                                       |
|               | hideFindIcon          |hide the find icon if true                                            |
|               | id                    |assigns an id                                                         |
|               | onChange              ||
|               | onChangeDelay         |sets the delay before the search bar will trigger the 'onChange' function|
|               | placeholder           |sets the placeholder search bar input                                 |
|               |                       |                                                                      |
| Slider        |                       |creates a slider for the children element pass to it                  |
|               | gap                   |sets the gap in between the child elements                            |