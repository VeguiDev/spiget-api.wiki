**Table of contents:**

- [Parameters](#parameters)
- [Methods](#methods)
  - [getRosurces](#getrosurces)
    - [Returns](#returns)
  - [getReviews](#getreviews)
    - [Returns](#returns-1)

## Parameters

* `id`: Number
* `name`: String
* `icon`: Object
  * `url`: String 
  * `data`: String *base64 encoded*
  * `hash`: String
  * `info`: String



## Methods

### getRosurces

Gets the resources that belong to the author.

#### Returns

List of [Resources](./resource-class)

### getReviews

Get reviews that belong to the author.

#### Returns

List of [Reviews](./review-class)
