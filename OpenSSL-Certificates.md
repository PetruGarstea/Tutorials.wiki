### -----------------CA Root----------------------
```bash
* openssl genrsa -out rootCA.key 2048
* openssl req -x509 -new -nodes -key rootCA.key -days 9999 -out rootCA.pem
```

### -----------------Self Signed------------------
```bash
* openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365
```

### -----------------Remove Password--------------
```bash
* openssl rsa -in key.pem -out key.pem
```

### -----------------Wild Card--------------------
```bash
* openssl genrsa -out portal.key 2048
* openssl req -new -key portal.key -out portal.csr -config portal.cnf
* openssl x509 -req -days 9999 -in portal.csr -CA rootCA.pem -CAkey rootCA.key -CA createserial -extensions v3_req -out portal.crt -extfile portal.cnf
```

### -----------------Portal Cnf--------------------
```bash
[req_distinguished_name]  
countryName = Country Name (2 letter code)  
stateOrProvinceName = State or Province Name (full name)  
localityName = Locality Name (eg, city)  
organizationName = Organization Name (eg, company name)  
organizationalUnitName  = Organizational Unit Name (eg, section)  
commonName = Common Name (eg, FQDN)  
commonName_max  = 64  
emailAddress = Email Address  
emailAddress_max = 40  

[req]  
distinguished_name = req_distinguished_name  
req_extensions = v3_req  

[v3_req]  
basicConstraints = CA:FALSE  
keyUsage = nonRepudiation, digitalSignature, keyEncipherment  
extendedKeyUsage = serverAuth  
subjectAltName = @alt_names  

[alt_names]  
DNS.1 = *.example.com  
```

### -----------------Check Cert------------------
```bash
openssl rsa -in key.pem -text -noout
openssl x509 -in portal.crt -text -noout
openssl req -in portal.csr -text -noout 
```

### -----------------Verify Cert------------------
```bash
penssl rsa -noout -modulus -in key.pem | openssl sha256
openssl x509 -noout -modulus -in portal.crt | openssl sha256
openssl req -noout -modulus -in portal.csr | openssl sha256
```

### -----------------Retrieve Cert------------------
```bash
openssl s_client -connect grafana.int.adgear.com:443 2>&1 < /dev/null | sed -n '/-----BEGIN/,/-----END/p' > cert.pem
```
