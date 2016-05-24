Generate key:
```
openssl genrsa -out myprivkey.key 2048
```

Generate CSR:
```
openssl req -new -sha256 -key myprivkey.key -out request.csr
```

Using CSR, generate a Certificate and then a Provisioning Profile:
* [https://developer.apple.com/account/ios/certificate/](https://developer.apple.com/account/ios/certificate/) (.cer file)
* [https://developer.apple.com/account/ios/profile/](https://developer.apple.com/account/ios/profile/) (.mobileprovision file)

[Generate p12 from cer + key](http://help.adobe.com/en_US/as3/iphone/WS144092a96ffef7cc-371badff126abc17b1f-7fff.html):
```
openssl x509 -in ios_development.cer -inform DER -out developer_identity.pem -outform PEM
openssl pkcs12 -export -inkey myprivkey.key -in developer_identity.pem -out iphone_dev.p12
```
