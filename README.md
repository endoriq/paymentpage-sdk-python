# Endoriq Python SDK for Payment Page

[![CI](https://github.com/endoriq/paymentpage-sdk-python/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/endoriq/paymentpage-sdk-python/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/endoriq/paymentpage-sdk-python)](https://github.com/endoriq/paymentpage-sdk-python/releases)

This is a set of libraries in the Python language to ease integration of your service
with the Endoriq Payment Page.

## Payment flow

![Payment flow](flow.png)

## Requirements

Python 3.9 or later.

## Installation

Install with pip:

```bash
pip install endoriq-sdk
```

## Usage

### Get URL for payment

```python
from payment_page_sdk.gate import Gate
from payment_page_sdk.payment import Payment

gate = Gate('secret')
payment = Payment('402')
payment.payment_id = 'some payment id'
payment.payment_amount = 1001
payment.payment_currency = 'USD'
base_url = 'https://paymentpage.endoriq.com'
payment_url = gate.get_purchase_payment_page_url(base_url, payment)
```

`payment_url` here is the signed URL.

### Get encrypted URL for payment

Pass an encryption key as the third argument to get an encrypted payment URL:

```python
payment_url = gate.get_purchase_payment_page_url(base_url, payment, 'encryption_key')
```

The encryption key should be at least 16 characters long.
The pycryptodome library used for encryption is installed automatically as a dependency of this package.

### Handle callback

You'll need to autoload this code in order to handle notifications:

```python
from payment_page_sdk.gate import Gate

gate = Gate('secret')
callback = gate.handle_callback(data)
```

`data` is the JSON data received from payment system;

`callback` is the Callback object describing properties received from payment system;
`callback` implements these methods:
1. `callback.get_payment_status()`
    Get payment status.
2. `callback.get_payment()`
    Get all payment data.
3. `callback.get_payment_id()`
    Get payment ID in your system.

## Tests

Run the test suite from the repository root:

```bash
python -m unittest discover -s tests -v
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
