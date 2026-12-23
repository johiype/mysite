---
author: Johith Iype
pubDatetime: 2026-05-09T04:58:53Z
modDatetime: 2026-05-09T00:00:00.000Z
title: Generate Self-Signed Certs using OpenSSL for Internal HTTPS/TLS Connections
slug: generate-self-signed-certs-for-internal-https-connection
featured: false
draft: false
hideEditPost: true
tags:
  - HTTPS/TLS
description: A quick guide on how to generate self-signed TLS certificates using OpenSSL for internal HTTPS Connections.
---
I was recently working on generating some self-signed TLS certificates for some internal web servers. I had taken some notes in my private wiki and I later thought of sharing it here as a blog post (after adding more details).

I should also confess that when reviewing this blog post before publishing, I had to edit all the SSL to TLS to try to stay accurate to the current standard although the both names are still interchangeable used even in business settings. SSL is an older encryption protocol whereas TLS is modern and the current standard.

## Basic Overview of Issuing Server Certificates

1. A servers’ TLS certificate is issued by a central trusted authority called Certificate Authority (CA). 
2. A server has to send a formal request, called Certificate Signing Request (CSR) to the CA requesting a TLS certificate. Once approved, the cert is issued for that server.
    
    The CA uses several methods to verify whether a CSR is legitimate - that is, the CSR is indeed sent by the server that’s requesting it and not a hacker trying to forge a certificate.
    
3. For a successful SSL connection between a client and a server, the client has to trust the CA that issued the TLS cert for the server. For this, the CA’s root certificate has to be installed in the client.
4. The client and the server uses these certificates to perform what we call TLS handshake where they exchange further information securely to create an encrypted connection through which actual communication happens.

## Let’s Generate Self-signed Certificate using OpenSSL

OpenSSL is a popular software library with CLI tools to generate certificates. We’ll use it on Debian for this exercise and then generate a server certificate for a local Apache web server.

1. **Generate CA private key and Root Certificate**

Run the below commands on a system with OpenSSL. It’s recommended to perform these steps on a system that’s secured with limited authorized access, because it holds the key of trust for your clients.

```jsx
# using RSA assymetric algo to generate ca.key
sudo openssl genrsa -out ca.key 4096
```

Use the above generated key and sha256 algorithm to generate a CA root certificate.

```bash
sudo openssl req -x509 -key ca.key -sha256 -days 3650 \
  -subj "/C=CA/ST=ON/L=Lab/O=JohsHome/OU=coreNetwork/CN=local-RootCA" \
  -addext "subjectAltName=DNS:local-RootCA" \
  -out ca.crt
  
# -days: validity of the certificate in days
# -x509: generate a ceritificate
```

- `-subj` : Contains details that help identify the server that owns the certificate.
- Certificates are tied to the server’s domain name and/or IP address and they can be multiple (if the server has an exposed IP address, a domain and multiple sub-domains).
    - The `CN=` field is legacy but it’s generally recommended to fill it in with the primary domain name or IP address for backward compatibility.
- The `ca.key` has to be kept secure and secret:
    - OpenSSL gives you the option to encrypt `ca.key` with a passphrase.
    - Change the permissions of `ca.key` to read-only for the root account.
- `ca.crt` is the *trusted root certificate .* We’ll use this later to generate the server certificate.

1. **Generate Server Certificate Signing Request (CSR)**

Let’s switch to your server to create a *certificate signing request* certificate. Make sure you have OpenSSL installed on it also.

```jsx
# using RSA assymetric algo to generate a private key
sudo openssl genrsa -out server.key 4096
```

Use the above generated key to generate a CSR certificate.

```bash
sudo openssl req -new -key server.key \
  -subj "/CN=10.71.203.35" \
  -addext "subjectAltName=IP:10.71.203.35,DNS:johServer.local" \
  -out server.csr
  
 # -new flag is used to generate a CSR file. 
 #  Without it, the default behavior of openssl req is the examine an existing csr file.
 
 # -addtext is to add extension fields like subjectAltName=
 
```

- The CSR acts as an application form containing the server's identity and its public key.
- But wait, where did it get the server’s public key?
    - The `server.key` is actually public-private key pair (generated using RSA asymmetric algo)! Yeah I know just viewing its contents you may think it’s just private key.
    - You can use OpenSSL command to extract the public key out from `server.key` if you want.
        
        `sudo openssl rsa -in server.key -pubout -out server.key`
        
- Since certificates are tied to the server’s IP address and domain names (including sub-domains), mention all the identifiers you’d like to apply this certificate to under `subjectAltName=` .
1. **Generate server certificate**
    
    Send the above generated CSR file to the CA server and run the below to generate the server certificate. 
    
    ```bash
    sudo openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
      -out server.crt -days 365 -sha256 -copy_extensions copyall
      
    # '-copy_extensions copyall' copies all extension fields from the CSR file 
    ```
    

Now that you generated a server certificate (`server.crt`), server key file (`server.key`) and CA root certificate (`ca.crt`) - let’s proceed to bind them to your local Apache web server and finally add the CA root certificate to your local clients. 

## Let’s bind the Certificate to an Apache Web Server

**Check status of the web server**

`sudo systemctl status apache2`

**Enable SSL module for apache web server** 

`sudo a2enmod ssl`

`a2enmod`  is a CLI command to enable modules for apache2

**Restart the web server to activate the module**

`sudo systemctl restart apache2`

**Let’s edit apache’s configuration file to point to our server certificate.**

For this demonstration I’ll be editing the config file for the default apache2 welcome home page and add TLS to it. The same steps applies to your custom site as well.

Edit your custom site config or the default config file:

`sudo nano /etc/apache2/sites-available/default-ssl.conf`

Locate the `<VirtualHost *default*:443>` block and add the below directives:

```bash
<VirtualHost _default_:443>
    ServerName your_domain_or_ip
    DocumentRoot /var/www/html

    SSLEngine on
    SSLCertificateFile /path/to/your/server.crt
    SSLCertificateKeyFile /path/to/your/server.key
</VirtualHost>

```

**Check your apache config files for any syntax errors**

`sudo apache2ctl configtest`

**Finally restart the server**

`sudo systemctl restart apache2`

**Do a quick test to check if the server is serving your self-signed certificate.**

`curl -Ivk https://server-address`

The certificate issuer field should tell you if it’s your self-signed certificate.

You can also verify through your browser by using it’s site certificate examiner


![openssl-apache-cert](@/assets/images/openssl-cert.png)


## **Install ca.crt on your client machines**

For the clients to trust and establish an encrypted HTTPS/TLS connection with the Apache server, the CA’s root certificate (`ca.crt`) has to be installed in their CA certificate store.

The steps to add the root certificates varies between clients from OS to browsers so I won’t be covering that here. Refer to the client documentation for information on this.
