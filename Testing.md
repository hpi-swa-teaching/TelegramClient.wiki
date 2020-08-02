We have written several tests to ensure code quality and to detect possible infections. You can find our tests [here](https://github.com/hpi-swa-teaching/TelegramClient/tree/develop/packages/TelegramClient-Tests.package). 

## Testing with Testdatacenter by Telegram
### Motivation
We use the so-called _tdlib_ (C-library) to communicate with Telegram. By using it we want to ensure that everything works correctly and we have unterstood the usage of the _tdlib_. This is why we want to test it. But because of authentication-reasons (MFA) we are not able to automate tests by using a normal telegram-account. Instead, we use the Testdatacenter provided by Telegram.

### Testdatacenter
Telegram uses serveral datacenters to manage their data. One of them is a datacenter which is used for development reasons. It accepts specific pairs of phone number and authentication code which will not change. With these codes you will be able to automate your tests.

We use the following specification:
`phonenumber: '9996621234'`
`authenticationcode: '22222'`