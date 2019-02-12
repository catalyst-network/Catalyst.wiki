### Using Openssl

* Install openssl package for your operating system from [here](https://www.openssl.org/related/binaries.html)
* Generate a private key: 
```
openssl genrsa 2048 > private.pem
```
* Generate the self signed certificate: 
```
openssl req -x509 -new -key private.pem -out public.pem
```
* Create the PFX file: 
```
openssl pkcs12 -export -in public.pem -inkey private.pem -out mycert.pfx
```