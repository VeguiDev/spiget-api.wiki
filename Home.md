Welcome to the documentation for the spiget node.js integration library.

# Getting Started

*Index:*

- [Basic](#basic)
    - [Installing](#installing)
    - [Main Class](./SpigetAPI%20Class)
- [API Objects](https://github.com/VeguiDev/spiget-api/wiki/Basic-Paginated-Response-&-Request)
- [Example](#example)

## Basic

This library has a main class called SpigetAPI, this class has all the necessary methods to interact with the API.


### Installing

Run this line in your terminal to install this package in your NPM project.

```bash
npm i spiget-api
```

### Usage

Import and instance the main class.

```ts
import SpigetAPI from 'spiget-api';

const api = new SpigetAPI("example_agent");
```

#### Example

```ts
import SpigetAPI from 'spiget-api';

// Here we instantiate the main class that has the basic methods to interact with the API.
const api = new SpigetAPI("example agent");

// here we obtain list of resources
let resources = await api.getResources();

console.log(resources); 

```