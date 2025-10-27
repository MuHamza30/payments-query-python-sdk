
# Pq Queryhistoricalpayments 400 Response Exception

## Structure

`PqQueryhistoricalpayments400ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error_name` | `str` | Required | The type of error. |
| `message` | `str` | Required | A description of the error |

## Example (as JSON)

```json
{
  "errorName": "entityIsNotConfigured",
  "message": "Entity is not configured to use this resource"
}
```

