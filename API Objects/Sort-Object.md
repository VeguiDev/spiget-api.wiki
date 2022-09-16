This object is used to tell the API how you want to order the response. For example if you want me to get the most downloaded resources.

**Index:**

- [Parameters](#parameters)
- [Object Example](#object-example)
- [Real Use Example](#real-use-example)

## Parameters

`must`: Can be *most* or *least*.

`field`: Its the name of the property that will be evaluated. *(Example: downloads)*

## Object Example

```json
{
    "must": "most",
    "field": "downloads"
}
```

## Real use Example

```ts

const api = new SpigetAPI("test");

const resources = await api.getResources({
    sort: {
        must: 'most',
        field: 'downloads'
    }
});
```