## Symmetric Cryptosystems


## asymmetric Cryptosystems

> search for openssl wiki, binaries

## openssl

>  openssl genrsa -out rsa.pem 1024

> openssl rsa -text -in private-key.pem -noout

> openssl rsa -in private-key.pem -pubout -text
> openssl rsa -in private-key.pem -pubout -out rsa-pub.pem


### Encrypt file using pubkey

> openssl pkeyutl -encrypt -inkey rsa-pub.pem -pubin -in file.txt -out encrypted_file.txt
 

### Decrypt file using private key

> openssl pkeyutl -decrypt -inkey private-key.pem  -in encrypted_file.txt -out result.txt


> Elliptic Curse Cryptography(椭圆曲线密码学)

> openssl ecparam -list_curves 


### Generate a ecc key

> openssl ecparam -genkey -name prime256v1 -out ecc-key.pem


> openssl ecparam -genkey -name prime256v1 -noout -out ecc-key.pem # don't contain parameters

### PEM(Privacy Enhanced Mail) 

PEM formats refers to the base64 wrapper for a binary format contained within, but does not specify any type or format for the binary data so that a PEM file may contain almost anything base64 encoded and wrapped with BEGIN and END lines

### DER(Distinguished Encoding Rules) 

DER format is created and stored in binary format.so it is a binary encoding for the x.509 certificates and private keys. incontract to PEM files, DER files do not contain human-readable plain text statement such as -----BEGIN PRIVATE KEY----- 


print  

> openssl ec -in ecc-key.pem -text 


print  binary

> openssl ec -in ecc-key.pem -pubout -out ecc-pub.pem



Root certificates


Generate a certificate 

> openssl req -x509 -sha256 -days 365 -key private-key.pem -out ecc-cert.pem

show certificate file contents

> openssl x509 -in ecc-cert.pem -text -noout 
Intermediate Certificates


Chain of trust

certificate version describe the version of the encoded certificate

+ v1 when the certificate does not include any extensions
+ v3 extensions are included as well


Serial number

the serial number is an alphanumeric string assigned by the certificate authority(CA)

It is unique for every certificate authority(CA)!!!

The issuer name and the serial number is unique to every single certificate

Issuer

The issuer field identifies the entity that has signed and issued the certificate and it includes the distinguished name


Subject

This contains the distinguished  name(DN) information for the certificate and includes several parameters:

CN: common Name
O: organization
L: locality or city
S: state or province 
C: country name


extensions - authority key identifier

the authority key identifier(AKI) extension provides the key identifier of the issuing certificate authority(CA) that signed the certificate

This value would match the subject key identifier value of the intermediate CA certificate

for self-signed (root) certificates AKI and SKI are matching

This is the hash value of the subject public key!!!


extensions - subject key identifier

Ths subject key identifier(SKI) extension provides a means of identifying certificates that contain a particular public key

this is the hash value of the certificate

extensions - basic constrant

This extension indicates whether a certificate is a certificate authority(CA) or not

If the certificate is a CA then additional information such as the depth of the hierarchy it can sign is specified

extensions - key usage

This extension specifies what a particular certificate may be used for

1.) digital signature - when the subject public key is used for certificate signing and entity authentication
2.) key encipherment - when the subject public key is used for key transport

An example is the TLS handshake when the two applications use asymmetric encryption to wrap around the exchange of a secret key that is ultimately used for the session.


> openssl req -x509 -key rsa.key -config certificate.conf -out cert-config.pem

