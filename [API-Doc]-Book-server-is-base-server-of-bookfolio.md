# API Doc
The API documentation records all APIs supported by the book server, and gives examples of input and output.

# API Design

## Book related API

### List all ebooks

**Request**

* URL: `/books`
* Method: `GET`
* Parameters: -

**Response**
```json
[
  {
    id: "a",
  },
  {
    id: "b",
  },
  ...
]
```