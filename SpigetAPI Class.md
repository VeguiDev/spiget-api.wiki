*Table of content:*

## Constructor

### Parameters

`agent_name`: Is the name of User Agent used to request API.

### Example

```typescript
const api = new SpigetAPI("example");
```

## API Instance

It is an instance of the SpigetAPI class that contains all the methods needed to interact with the spiget Rest API.

### Methods

> getAuthors

#### Parameters

`options` *(optional)*: Its a [Basic Paginated Request](./Basic%20Paginated%20Response%20%26%20Request#Request)

#### Example

##### Request

```ts
const auhors = await api.getAuthors();
```

##### Response

```json
[
    {
        "id":1,
        "name":"Author Example",
        "icon": {
            "data":"base64string",
            "url":"http://url/to/the/image",
            "hash":"sadsfsfsf",
            "info":"161615616516"
        }
    }
]
```