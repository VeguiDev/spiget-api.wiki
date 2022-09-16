# Basic Paginated Response/Request

**Index:**

- [Response](#response)
- [Request](#request)

## Response

### Headers

Headers of paginated response.

`x-page-count`: *Number of available pages.*

`x-page-index`: *Index of response page.*

`x-page-size:` *Size of the list in response body.*

## Request

It is the request to an endpoint that returns a paginated list.

### Body

`page` *(optional)*: It is the index of the page. *Default:1*

`sort` *(optional)*: Sort the response according to a field.
[object](#)

`fields` *(optional)*: List that contains the parameters that will be in the objects of the list.

`size` *(optional)*: Size of the list returned.

### Example

Example requesting resources (/api/v2/resources).

```json
{
    "size": 10,
    "page": 1,
    "fields": ["id","title", "description", "downloads"],
    "sort": {
        "must": "most",
        "field": "downloads"
    }
}
```