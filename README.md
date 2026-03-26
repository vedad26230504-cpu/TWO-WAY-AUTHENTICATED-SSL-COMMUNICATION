# TWO-WAY-AUTHENTICATED-SSL-COMMUNICATION

# 🔐 Two-Way Authenticated SSL Communication using X.509 Certificates

## Overview
This project implements **mutual SSL/TLS authentication** using **X.509 Certificate Authority (CA) certificates** to establish a secure communication channel between a client and a server.

Unlike one-way TLS, this system verifies both the client and the server during the handshake, ensuring strong authentication and protection against man-in-the-middle attacks.

The project demonstrates how **Public Key Infrastructure (PKI)** and **TLS handshake mechanisms** can be used to build secure and trusted communication.

---

## Key Features

- Implemented **two-way TLS authentication**
- Generated and managed **X.509 CA, server, and client certificates**
- Configured secure communication using **OpenSSL**
- Verified certificate validation on both client and server
- Established encrypted communication channel

---

## Technologies Used

- OpenSSL  
- X.509 Certificates  
- TLS / SSL Protocol  
- Public Key Infrastructure (PKI)  
- Apache / Nginx  
- Java KeyStore / PKCS#12  

---

## Implementation Steps

1. Created a root Certificate Authority (CA)
2. Generated server and client certificates signed by the CA
3. Configured server to require client certificate authentication
4. Configured client to trust CA certificate
5. Performed TLS handshake with mutual verification
6. Established encrypted communication channel

---

## Security Concepts Demonstrated

- Public Key Infrastructure (PKI)
- Mutual TLS Authentication
- Certificate Validation
- Secure Handshake Process
- Encryption & Secure Communication
- Protection against Man-in-the-Middle attacks

---

## Use Cases

- Secure enterprise communication
- Financial systems
- Healthcare data exchange
- API authentication
- Secure client-server applications

---

## Why this project

This project demonstrates practical understanding of:

- Network security
- TLS / SSL internals
- Certificate-based authentication
- Secure system design

These concepts are important for **Cybersecurity / SOC / Security Analyst roles**.
