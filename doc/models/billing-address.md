
# Billing Address

Contains the billing address information.

## Structure

`BillingAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address_1` | `str` | Required | Address line 1<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80` |
| `address_2` | `str` | Optional | Address line 2<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80` |
| `address_3` | `str` | Optional | Address line 3<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80` |
| `postal_code` | `str` | Optional | Required for all countries except the following:            * IE<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `15` |
| `city` | `str` | Required | Address City<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `state` | `str` | Optional | Address State<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `30` |
| `country_code` | `str` | Required | Must be provided in [ISO 3166-1 alpha-2 format](/products/reference/supported-countries-currencies#iso-country-codes). |

## Example (as JSON)

```json
{
  "address1": "address14",
  "address2": "address28",
  "address3": "address36",
  "postalCode": "postalCode8",
  "city": "city6",
  "state": "state2",
  "countryCode": "countryCode8"
}
```

