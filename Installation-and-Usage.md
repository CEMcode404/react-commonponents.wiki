# How to get started<br>

## Installation 
To install React-commonponents, use the following npm command:

```bash
npm install react-commonponents
```
## Usage
After installation, you can import and use components in your React application. Here's a basic example:

```bash
import React from 'react';
import { Carousel } from 'react-commonponents';

function MyImages() {

  function addItem() {
     //add item
  }

  function removeItem() {
     // remove item
  }

  return (
    <div>
     <h1>Carousel</h1>
     <button onClick={addItem}>Add Item</button>
     <button onClick={removeItem}>Remove Item</button>

     <Carousel gap="1rem">
       <img src="http://www.example.com/samplePhoto" alt="sample photo"/>
       <img src="http://www.example.com/samplePhoto" alt="sample photo"/>
       <img src="http://www.example.com/samplePhoto" alt="sample photo"/>
     </Carousel>
    </div>
  );
}

export default MyImages;
```

This is the result:

![Carousel Component in action](https://github.com/CEMcode404/react-commonponents/blob/main/Wiki/assets/Carousel%20(1000).gif)


