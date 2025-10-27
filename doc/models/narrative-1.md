
# Narrative 1

The text that appears on your customer's statement. Used to identify the merchant.

## Structure

`Narrative1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `line_1` | `str` | Required | The first line of the narrative which appears on your customer's statement (24 characters max. If character is not supported it is replaced with a space). |
| `line_2` | `str` | Optional | Additional details about the payment e.g. order number, telephone number. |

## Example (as JSON)

```json
{
  "line1": "line12",
  "line2": "line24"
}
```

