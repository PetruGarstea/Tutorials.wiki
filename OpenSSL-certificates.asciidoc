### -----------------CA Root----------------------
* openssl genrsa -out rootCA.key 2048
* openssl req -x509 -new -nodes -key rootCA.key -days 9999 -out rootCA.pem

### -----------------Self Signed------------------
* openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365

### -----------------Remove Password--------------
* openssl rsa -in key.pem -out key.pem

### -----------------Wild Card--------------------
* openssl genrsa -out portal.key 2048
* openssl req -new -key portal.key -out portal.csr -config portal.cnf
* openssl x509 -req -days 9999 -in portal.csr -CA rootCA.pem -CAkey rootCA.key -CA createserial -extensions v3_req -out portal.crt -extfile portal.cnf

