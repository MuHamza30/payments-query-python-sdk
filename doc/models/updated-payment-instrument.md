
# Updated Payment Instrument

Details of the updated payment instrument.

## Structure

`UpdatedPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `applied_network_token` | `bool` | Optional | Returned if the payment instrument was swapped for a network token. |
| `mtype` | [`TypeEnum`](../../doc/models/type-enum.md) | Optional | - |
| `account_updater_message` | [`AccountUpdaterMessageEnum`](../../doc/models/account-updater-message-enum.md) | Optional | Details on the type of payment instrument update. |
| `card_number` | `str` | Optional | - |
| `card_bin` | `str` | Optional | The updated card BIN (Bank Identification Number). |
| `last_four` | `str` | Optional | The four digits of the updated card. Some characters may be obfuscated with a * if the PAN length is less than 16 characters. |
| `expiry_date` | [`ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. |
| `card_brand` | `str` | Optional | The brand of the updated card. In rare circumstances a card may be reissued under a different brand. |
| `funding_type` | `str` | Optional | How the card is funded. |
| `country_code` | `str` | Optional | - |

## Example (as JSON)

```json
{
  "type": "card/plain+masked",
  "accountUpdaterMessage": "The account number was changed",
  "cardBin": "444433",
  "lastFour": "1111",
  "appliedNetworkToken": false,
  "cardNumber": "cardNumber0"
}
```

