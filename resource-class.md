**Table of contents:**

- [Parameters](#parameters)
- [Methods](#methods)
  - [getDownloadUrl](#getdownloadurl)
    - [Parameters](#parameters-1)
  - [getReviews](#getreviews)
    - [Parameters](#parameters-2)
    - [Return Array of Review](#return-array-of-review)
  - [getUpdates](#getupdates)
    - [Parameters](#parameters-3)
    - [Return Array of Update](#return-array-of-update)
  - [getUpdate](#getupdate)
    - [Parameters](#parameters-4)
    - [Return Update](#return-update)
  - [getVersions](#getversions)
    - [Parameters](#parameters-5)
    - [Return Array of Version](#return-array-of-version)
  - [getVersion](#getversion)
    - [Parameters](#parameters-6)
    - [Return Version](#return-version)

## Parameters

* `external`: Boolean
* `id`: Number
* `file`: [ResourceFile](./file-resource)
* `likes`: Number
* `name`: String
* `version`: [ResourceVersion]
* `author`: [Author](./author-class)
* `category`: [Category](./category-class)
* `rating`: [Rating]
* `icon`:
  * `url`: String
  * `data`: String *base64 encoded*
  * `hash`: String
  * `info`: String
* `releaseDate`: Number
* `updateDate`: Number
* `downloads`: Number
* `premium`: Boolean
* `existenceStatus`: Number
* `versions`: [ResourceVersion]
* `updates`: Object
  * `id`: Number
* `reviews`: Object
  * `id`: Number
* `price`: Number
* `description`: String
* `links`: Object
  * [String]: String
* `testedVersions`; Array of String
* `contributors`: String
* `tag`: String
* `sourceCodeLink`: String
* `supportedLanguages`: String

## Methods

### getDownloadUrl

Generate a url to download the resource.

#### Parameters

* `options` *(optional)*:
  * `verison`: Number or "latest"

### getReviews

Get a list of reviews of this resource.

#### Parameters

* `options` *(optional)*: [Basic Paginated Request](./Basic%20Paginated%20Response%20&%20Request#request)

#### Return Array of [Review](./review-class)

### getUpdates

Get a list of updates of this resource.

#### Parameters

* `options` *(optional)*: [Basic Paginated Request](./Basic%20Paginated%20Response%20&%20Request#request)

#### Return Array of [Update](./update-class)

### getUpdate

Get updates of this resource.

#### Parameters

* `id`: Its update id number.

#### Return [Update](./update-class)

### getVersions

Get a list of versions of this resource.

#### Parameters

* `options` *(optional)*: [Basic Paginated Request](./Basic%20Paginated%20Response%20&%20Request#request)

#### Return Array of [Version](./version-class)

### getVersion

Get a version of this resource.

#### Parameters

* `id`: Its a version id number or "latest".

#### Return [Version](./version-class)