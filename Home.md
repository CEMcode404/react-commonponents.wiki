Welcome to the react-commonponents wiki!



| Components    | Properties            | Type/Value               |  Description                                                    | 
| ------------- | --------------------- |--------------------------|-----------------------------------------------------------------|
| Carousel      |                       |                          |Allows you to a display a selection of rotating elements/images. |
|               | blurEdges             |boolean                   |Blur the edges of the carousel if true.                          |
|               | direction             |string - RIGHT \| LEFT|Set the direction of the carousel to either RIGHT or LEFT.       |
|               | gap                   |string - any acceptable css units (eg., rem, px) |Set the amount of space between the child elements.|
|               | speed                 |string - any acceptable css time units (eg., ms, s)|Set the scroll animation speed.         |
|               | width                 |string - any acceptable css units (eg., rem, px)|Set the width of the carousel.             |
|               |                       ||                                                                             |
| Dialog        |                       ||An enhanced version of the dialog element                                    |
|               | backDropClickCallBack |function - (void) => void|Triggers on backdrop click (usually use to close dialog).      |
|               | isOpen                |boolean|Open the dialog if true.                                                     |
|               | onClick               |function - (event) => void|Triggers when clicking the dialog.                                           |
|               |                       ||                                                                             |
| Dropdown      |                       ||A container use to toggle element to hidden.                                 |
|               | className             |string|Assign class to dropdown.                                                    |
|               | isHidden              |boolean|Hide dropdown children if true.                                              |
|               | minHeight             |string - any acceptable css units (eg., rem, px)|Set minimum height.                                                          |
|               | transitionSpeed       |number|Set the animation speed.                                                     |
|               |                       ||                                                                             |
| ImageViewer   |                       ||Open a dialog showing a list of images one by one.                           |
|               | className             |string|Assign a class.                                                              |
|               | crossOrigin           |CrossOrigin - "anonymous" \| "use-credentials" \| "" \| undefined|Set the images cross origin value.                                           |
|               | imgSrcs               |string[]|Set the array of image sources to be displayed.                              |
|               | isOpen                |boolean|Open the ImageViewer if true.                                                |
|               | onClose               |function - (void) => void|Triggers after the close button is click.                                    |
|               |                       ||                                                                             |
| InView        |                       ||A component version of the intersection observer.                            |
|               | children              |function - ({inView: boolean, entry: IntersectionObserverEntry}) => ReactNode|A function containing two parameters, 'inView' which is a boolean that is true if the InView component is intersecting with the root element and 'entry' which contains the native IntersectionObserverEntry.       |
|               | className             |string|Assign a class.                                                              |
|               | root                  |Element \| Document \| null|The element that is used as the viewport for checking visibility of the target. Must be the ancestor of the target. Defaults to the browser viewport if not specified or if null.                                  |
|               | rootMargin            |string|Margin around the root. Can have values similar to the CSS [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) property, e.g. "10px 20px 30px 40px" (top, right, bottom, left). The values can be percentages. This set of values serves to grow or shrink each side of the root element's bounding box before computing intersections. Defaults to all zeros.                                                                                                 |
|               | threshold             |number \| number[]|Either a single number or an array of numbers which indicate at what percentage of the target's visibility the observer's callback should be executed. If you only want to detect when visibility passes the 50% mark, you can use a value of 0.5. If you want the callback to run every time visibility passes another 25%, you would specify the array [0, 0.25, 0.5, 0.75, 1]. The default is 0 (meaning as soon as even one pixel is visible, the callback will be run). A value of 1.0 means that the threshold isn't considered passed until every pixel is visible.                                                                        |
|               |                                                                                                      |
| Pagination    |                       ||Create pagination for children elements pass to it.                          |
|               | activeColor           |string - any acceptable css color value|Set the background color of the current page number.                         |
|               | className             |string|Assign a class.                                                              |
|               | insertFooterElement   |ReactElement|Insert an element in between the children and the page numbers which persist across all the pages.|
|               | maxItemsPerPage       |number|Set the maximum no of child elements per page (minimum is 1).                |
|               | noOfPageVisible       |number|Set the number of page numbers visible (minimum is 3).                       |
|               |                       ||                                                                             |
| SearchBar     |                       ||Search bar that allows you to display an array of items.                     |
|               | className             |string|Assign a class.                                                              |
|               | disabled              |boolean|Disable the search bar if true.                                              |
|               | formatFunc            |(any \| \<T\>) => ReactElement|A function use to map the search result to your template(react element).     |
|               | findIconColor         |string - any acceptable css color value|Set the color of the find icon.                                              |
|               | hideFindIcon          |boolean|Hide the find icon if true.                                                  |
|               | id                    |string|Assign an id.                                                                |
|               | onChange              |({inputValue, resolveCallback, waitForCallback}) => any[] \| \<T[]\> \| Waiting |Triggers after on change event and should return an array. This function provides helper object as a parameter which contains the inputValue, resolveCallback (function use to resolve asynchronous request and pass the data as argument), and waitForCallback (a function that should be invoke on return to notify the search bar to wait for asynchronous request).|
|               | onChangeDelay         |number|Set the delay before the search bar will trigger the 'onChange' function.    |
|               | placeholder           |string|Set the placeholder search bar input.                                        |
|               |                       ||                                                                             |
| Slider        |                       ||Create a slider for the children element pass to it.                         |
|               | gap                   |string - any acceptable css units (eg., rem, px)|Set the gap in between the child elements.                                   |