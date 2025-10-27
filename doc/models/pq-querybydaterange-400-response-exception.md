
# Pq Querybydaterange 400 Response Exception

## Structure

`PqQuerybydaterange400ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error_name` | `str` | Required | The type of error. |
| `message` | `str` | Required | A description of the error. |

## Example (as JSON)

```json
{
  "errorName": "invalidPageSize",
  "message": "Provided page size is not valid."
}
```

