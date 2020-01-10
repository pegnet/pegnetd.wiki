# PegNet Transactions

In PegNet, there are two types of transactions:
- Like-kind (e.g. sending 50 if this differs from the input "type", the input/output pair is a conversion from address A to B)
- Conversion (e.g. converting 50 pFCT from address A to pUSD at the same address)

These two types can be composed using the same datastructures defined below.,

## Transaction Batch Entry (version 1)

Conforming to [FATIP-103](https://github.com/Factom-Asset-Tokens/FAT/blob/master/fatips/103.md#salting-hashing-and-signing), this Entry type contains a timestamp as the first External-ID along with the subsequent RCD and signature pairs.

The content field is where PegNet specific logic lives:

```JS
{
    "version": 1,
    "transactions": [
        <TRANSACTION OBJECT 0>,
        <TRANSACTION OBJECT 1>,
        <TRANSACTION OBJECT 2>
    ]
}
```

- At least one transaction object must be included in the transactions array
- The entry must be signed by all unique input addresses in order to be valid
- All transactions are executed in order
- If any individual transaction is invalid or does not have sufficient funds to cover the outputs, the entire batch of transactions is cancelled

## Transaction Object (version 1)

Within a Transaction Batch Entry, there can be many individual transactions. These take the form of:

A single input, multiple output transfer of value.
```JS
{
    "input": {
        "address": <FACTOID ADDRESS: string>,
        "type": <TOKEN TICKER: string>,
        "amount": <AMOUNT AVAILABLE TO SEND: positive integer>
    },
    "transfers": [
        {
            "address": <FACTOID ADDRESS: string>,
            "amount": <AMOUNT TO SEND TO THIS OUTPUT: positive integer>}
        }
        ...
    ],
    "metadata": <ANY JSON OBJECT TO ADD MISC INFORMATION>
}
```

Or a single input, single output conversion of value.

```JS
{
    "input": {
        "address": <FACTOID ADDRESS: string>,
        "type": <TOKEN TICKER: string>,
        "amount": <AMOUNT AVAILABLE TO SEND: positive integer>
    },
    "conversion": <TOKEN TICKER: string>,
    "metadata": <ANY JSON OBJECT TO ADD MISC INFORMATION>
}
```

### Examples

Sending 50 PEG to two different addresses in a single transaction:
```JS
{
    "input": {
        "address": "FA2jK2HcLnRdS94dEcU27rF3meoJfpUcZPSinpb7AwQvPRY6RL1Q",
        "type": "PEG",
        "amount": 50
    },
    "transfers": [
        {"address": "FA3heCmxKCk1tCCfiAMDmX8Ctg6XTQjRRaJrF5Jagc9rbo7wqQLV", "amount": 30},
        {"address": "FA3tmyjSCo5hPHZn12GGBEMjrvK4ZpVv5XV1nuL2Rd1jgTjVTuJX", "amount": 20}
    ]
}
```

Burns are to be represented by spending to the reserved burn address, rather than by providing more inputs that outputs.


To represent a conversion of 50 PEG --> ?? pUSD:

```JS
{
    "input": {
        "address": "FA2jK2HcLnRdS94dEcU27rF3meoJfpUcZPSinpb7AwQvPRY6RL1Q"
        "type": "PEG",
        "amount": 50
    },
    "conversion": "pUSD"
}
```

Other forms of conversions are not yet supported, but are planned for future JSON versions:
- An unknown input amount ?? PEG --> 50 pUSD
- At most 50 PEG --> 50 pUSD (If overestimated, remainder returned to input address. If underestimated, conversion is invalid.)
