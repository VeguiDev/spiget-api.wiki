Welcome to the documentation for the spiget node.js integration library.

# Getting Started

*Index:*

- [Basic](#basic)
    - [Main Class](#main-class-spigetapi)
- [API Objects](https://github.com/VeguiDev/spiget-api/wiki/Basic-Paginated-Response-&-Request)
- [Example](#example)

## Basic

This library has a main class called SpigetAPI, this class has all the necessary methods to interact with the API.

### Main Class (SpigetAPI)

The constructor of this class has a required parameter which must be a string, which can contain anything.

```ts

const api = new SpigetAPI("example agent");

```

**Methods:**

*To access all these methods you must instantiate the class.*

> api.getResources(options?)

This method gets a list of resources.

**Parameters:**

    `options` *optional*: It is an object that contains settings for the request. [More](#)

## Example

```ts
import SpigetAPI from 'spiget-api';

// Here we instantiate the main class that has the basic methods to interact with the API.
const api = new SpigetAPI("example agent");

// here we obtain list of resources
let resources = await api.getResources();

console.log(resources); 

```