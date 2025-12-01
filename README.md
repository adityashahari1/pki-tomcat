# Simple PKI Infrastructure + Tomcat HTTPS Configuration

This project implements a complete two-tier Public Key Infrastructure (PKI) consisting of:

- **Root Certificate Authority (Root CA)**
- **Intermediate / Signing Certificate Authority (Signing CA)**
- **TLS Server Certificate**
- **Tomcat HTTPS deployment using a PKCS#12 keystore**

---

## 📁 Project Structure

Below is the structure of this PKI project (excluding private keys and keystores, which are ignored for security):
```
pki/
├── .gitignore
├── ca
│ ├── ca-chain.crt
│ ├── root-ca
│ │ ├── *.pem # Issued certificates (public)
│ │ ├── db # OpenSSL CA database
│ │ └── private # Root CA private key 
│ ├── root-ca.crt # Root CA certificate (public)
│ ├── root-ca.csr
│ ├── signing-ca
│ │ ├── *.pem # Issued certificates (public)
│ │ ├── db # Intermediate CA database
│ │ └── private # Signing CA private key 
│ ├── signing-ca.crt # Signing CA certificate (public)
│ └── signing-ca.csr
├── certs
│ ├── server.crt # Server certificate
│ ├── server.csr
│ ├── server.key # Ignored in git
│ └── tomcat.p12 # Keystore 
├── crl
├── etc
│ ├── email.conf
│ ├── root-ca.conf # Root CA OpenSSL config
│ ├── server.conf
│ └── signing-ca.conf # Signing CA OpenSSL config
└── tomcat.p12 # Duplicate 
```

---

## 🔐 PKI Overview

The PKI consists of two levels:

1. **Root CA**  
   - Generates its own private key and self-signed certificate  
   - Used only to sign the Signing CA certificate  

2. **Signing CA (Intermediate CA)**  
   - Issues end-entity certificates (server/email certificates)  
   - Signed by the Root CA to maintain trust hierarchy  

3. **Server Certificate**  
   - Contains CN/SAN such as `localhost`  
   - Signed by Signing CA  
   - Packaged into a PKCS#12 keystore for Tomcat  

4. **Certificate Chain**

---

## 🛠️ Steps Performed

### 1. Created the PKI directory structure  
OpenSSL database files, serial number files, and private key directories were initialized manually as required for CA operations.

### 2. Generated Root CA  
- Created password-protected private key  
- Created CSR  
- Self-signed certificate using `root-ca.conf`

### 3. Generated Signing CA  
- Created private key + CSR  
- Signed the Signing CA certificate using the Root CA  
- Constructed the full CA chain (`ca-chain.crt`)

### 4. Generated Server TLS Certificate  
- Created server key + CSR  
- Issued certificate using Signing CA with `server_ext` SAN field  
- Verified chain with `openssl verify`

### 5. Prepared Tomcat Keystore  
Converted to PKCS#12 using:
openssl pkcs12 -export
-in certs/server.crt
-inkey certs/server.key
-certfile ca/ca-chain.crt
-out certs/tomcat.p12

### 6. Enabled HTTPS on Tomcat  
Added the following connector to `server.xml`:

```xml
<Connector port="8443"
           protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="150" SSLEnabled="true">
    <SSLHostConfig>
        <Certificate
            certificateKeystoreFile="conf/tomcat.p12"
            certificateKeystorePassword="YOURPASSWORD"
            certificateKeystoreType="PKCS12"
            type="RSA" />
    </SSLHostConfig>
</Connector>
```
### 7. Tomcat was restarted and HTTPS became available at:
https://localhost:8443/

