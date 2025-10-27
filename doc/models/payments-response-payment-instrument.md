
# Payments Response Payment Instrument

## Structure

`PaymentsResponsePaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Optional | - |
| `card_bin` | `str` | Optional | - |
| `last_four` | `str` | Optional | - |
| `country_code` | `str` | Optional | - |
| `expiry_date` | [`ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. |
| `card_brand` | `str` | Optional | - |
| `funding_type` | `str` | Optional | - |
| `category` | `str` | Optional | - |
| `issuer_name` | `str` | Optional | - |
| `payment_account_reference` | `str` | Optional | - |

## Example (as JSON)

```json
{
  "type": "type6",
  "cardBin": "cardBin0",
  "lastFour": "lastFour0",
  "countryCode": "countryCode0",
  "expiryDate": {
    "year": 20,
    "month": 244
  }
}
```

