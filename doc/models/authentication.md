
# Authentication

Object that contains authentication related information.

## Structure

`Authentication`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `str` | Optional | The version of 3DS used to process the transaction.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` |
| `mtype` | `str` | Optional | - |
| `authentication_value` | `str` | Optional | - |
| `eci` | `str` | Optional | Electronic Commerce Indicator (ECI). Indicates the outcome of the 3DS authentication.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2` |
| `transaction_id` | `str` | Optional | A transaction identifier.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` |
| `cryptogram_algorithm` | [`int`](../../doc/models/number.md) | Optional | - |
| `challenge_preference` | `str` | Optional | - |
| `authentication_flow` | `str` | Optional | - |
| `network_score` | `str` | Optional | - |
| `brand` | `str` | Optional | - |

## Example (as JSON)

```json
{
  "version": "2.2.0",
  "type": "type2",
  "authenticationValue": "authenticationValue0",
  "eci": "eci8",
  "transactionId": "transactionId8"
}
```

