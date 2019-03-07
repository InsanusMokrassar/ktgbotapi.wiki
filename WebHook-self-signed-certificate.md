If you want to use self signed certificate, you will need to create

* Java Key Store (*.jks) file
* Public key file

You can see the next code which may help you if you are working under linux:

```bash

DOMAIN=YOURDOMAIN.EXAMPLE
JKS_FILENAME=keyStore
PKCS_FILENAME=pkcs
PEM_FILENAME=certificate
PUBKEY_FILENAME=pubkey
KEYSTORE_PASSWORD=YOURPASSWORD


keytool -genkey -keyalg RSA -alias $DOMAIN -keystore "$JKS_FILENAME.jks" -storepass $KEYSTORE_PASSWORD -validity 360 -keysize 2048
keytool -importkeystore -srckeystore "$JKS_FILENAME.jks" -destkeystore "$PKCS_FILENAME.p12" -srcstoretype jks -deststoretype pkcs12
openssl pkcs12 -in "$PKCS_FILENAME.p12" -out "$PEM_FILENAME.pem"
openssl rsa -in "$PEM_FILENAME.pem" -out "$PUBKEY_FILENAME.pem" -outform PEM -pubout

```

Unfortunately, this code require to input some info (or just skip) and typing password for keystore (when we need to create certificate pem, for example) and create password for domain alias.
