## Troubleshooting

You may encounter a problem with an error message including `SELF_SIGNED_CERT_IN_CHAIN`.
This is often a result of changes in OSX's security system; try reinstalling Node.js.

If that does not work, turn off SSL checking with the following instructions:

``` bash

npm config set strict-ssl=false
npm install leapjs -v0.4.1

````