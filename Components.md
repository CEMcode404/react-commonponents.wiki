# Components

## Carousel

The carousel exhibits a horizontal display of its child elements, continuously looping and rotating them. Any dynamic removal or addition of child elements triggers a re-render of the carousel. Upon window resize, initial rendering, or subsequent re-renders, the carousel ceases animation if the cumulative width of the child elements equals or is less than the carousel width. Conversely, the animation resumes when the combined width of the child elements surpasses the width of the carousel.

Example: 

```
function MyLogos() {

}
```

## Dialog

This dialog component represents an upgraded iteration of the native HTML Dialog element, incorporating an additional feature that allows users to interact with the backdrop to trigger specific actions.

Example:

```
function Notification() {

}
```

## Dropdown

The dropdown component features a smooth hiding animation that vertically descends, creating a visually appealing effect when the isHidden prop is set to true. Conversely, when transitioning to an open state (i.e., when the isHidden prop is set to false), the dropdown employs an upward animation, enhancing the user experience with a seamless and aesthetically pleasing reveal.

Example:

```
function Question() {

}
```
## ImageViewer


The ImageViewer component serves as an interactive image viewer, allowing users to navigate through an array of image sources. When triggered, it opens a dialog displaying images sequentially, accompanied by next and previous buttons for effortless navigation. In case an empty array is provided, the ImageViewer graciously presents a notification indicating the absence of images.

Additionally, the ImageViewer incorporates a close button, which, when clicked, triggers the onClose event, providing developers with a customizable way to handle the closing action. This combination of features enhances the ImageViewer's versatility, providing a user-friendly and responsive image viewing experience.

Example:

```
function Images() {

}
```

## InView

The InView component serves as a wrapper for the native JavaScript Intersection Observer. It accepts a function as its child, with two arguments that must return a ReactNode. The first argument is a boolean state representing the detection of intersection with the viewport or the target element by the Intersection Observer. The second argument is the IntersectionObserverEntry object, provided by the JavaScript Intersection Observer. This design allows developers to easily integrate intersection-related logic into their React applications, providing flexibility and control over rendering based on the visibility of elements in the viewport.

Example:

```
function ChangeColor() {

}
```

## Pagination

The Pagination component divides its children into groups to facilitate pagination, rendering only one group at a time. It dynamically generates clickable page numbers for navigation purposes. Notably, it avoids displaying page numbers if there are fewer than two pages, ensuring a clean and uncluttered interface.

Moreover, the component offers the flexibility to set a footer element using the insertFooterElement prop. This footer is strategically positioned between the children and the page numbers, persisting across changes in page numbers or navigation. This feature enhances the component's customization, allowing developers to integrate additional content seamlessly into the pagination structure.

Example:

```
function Movies() {

}
```

## SearchBar

The SearchBar, an advanced iteration of the input element tailored for search functionality, introduces key features to enhance the search experience, including a real-time typing notification for immediate user feedback.

The SearchBar's **onChange** prop accepts a function that should either return an array or the value necessary for signaling asynchronous operations, obtained from the waitForCallback function. This function triggers after a specified delay, preventing premature firing during continuous typing.

Within the onChange function, a single helper parameter is provided—an object containing:

**inputValue**: The current value of the input.

**resolveCallback**: A function facilitating the passage of data, typically an array, useful for asynchronous requests.

**waitForCallback**: A function that, when invoked, returns a value necessary for signaling ongoing asynchronous operations. This value must be returned by the onChange function to indicate that the SearchBar should wait for the asynchronous operation to complete. The actual data from the asynchronous operation is conveyed through the resolveCallback function.

Additionally, the SearchBar includes a **formatFunc** prop. This prop is a function that provides a parameter shaped like the data passed via onChange. The role of formatFunc is to return a template—an element where the data from the argument will be mapped. This feature allows developers to customize the visual representation of search results according to their specific requirements.

If multiple instances of the SearchBar are present on a single page, it's recommended to fill the **id** prop with a unique identifier for each instance to ensure proper differentiation and prevent conflicts.

In summary, the SearchBar provides a comprehensive solution for advanced search functionalities, featuring responsive user feedback, effective handling of asynchronous operations, and the ability to customize the visual representation of search results through the formatFunc prop.

Example:

```
function MovieFinder() {

}
```

## Slider

The Slider component is designed to create a horizontal slider from the children passed to it. This component features right and left arrow buttons, allowing users to navigate through the content by sliding it either to the right or left. The intuitive interface and arrow buttons make it easy for users to interact with and explore the content within the slider.

Example:

```
function MyProducts() {

}
```


