--- PKI LAB ---

A small hands on project where I played both sides of a security team; a developer who asks for a signature or a certificate, and the person who is in charge of verifying and signing.
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
What I did:
1. Built my own certificate authority with OpenSSL 
2. Went through a certificate's whole life; from requests, checks, issue, renew, revoke, and expiry
3. Published a small certificate revocation list that lets the revoked certificates fail the checks
4. Checked the expiry timeline and dates of the certificates
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
What I learnt:
1. A certificate can seem legitimate and can still fail a check, so it's important to verify before procceeding to the next steps.
2. THe hashes must come from the the builds and requests sent to you and the ones you generate from the files provided; You must compare them to make sure the file is intact.
3. A valid signature and a trusted signer means completely different things. It is important that the ecrtificate signer is a trusted 3rd party.
4. Private keys must never be sent and must always remain with the owner. If not, it violates the very principle of cryptography and confidentiality.
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
Commands used:
--> openssl genrsa -aes256 -out privateca.key 4096

This is used to create a private key using openssl

--> openssl rsa -pubout -in privateca.key -out publica.key'

This is used to create a public key from the private key created before

--> openssl req -config openssl.conf -new -key first.key -subj '/CN=app.lab.local' -out first.csr

This is used to create a certificate sign request by the developer using their key, openssl configuation file, with the common name mentioned that is needed for the certificate

--> openssl req -config openssl.conf -key privateca.key -new -x509 -days 7300 -sha256 -out rootcert.crt

This is used to make oneself a certificate authority and to generate a root certificate

--> openssl req -in first.csr -noout -verify

This is used by the certificate authority to check if the csr is legitimate or not (THey must also check if there is no private key mishandled within the csr fro security reasons)

--> openssl ca -config openssl.conf -extensions server_cert -days 100 -notext -md sha256 -in first.csr -out first.crt

This is used by the certificate authority to actually issue the certificate if the reuest passess the above test. Extensions are used to assign the use case for the certificate.
This particular command makes the certificate valid for 100 days before expiry, also uses sha256 algorithm for hashing and in turn verification.

--> openssl verify -CAfile rootcert.crt  first.crt

To verify the signed certificate to its rootcertificate

--> openssl x509 -in first.crt -noout -serial

To know the serial number of gthe certifiacte you would like to revoke as a cerificate authority

-->openssl ca -config openssl.conf -revoke 1000.pem -crl_reason keyCompromise

To revoke the key of serial no. 1000 due to key compromise 

--> openssl ca -config openssl.conf -gencrl -out cauth.crl

This is used to generate a certicate revocation list used to cross verify the validity of their certicates by the users.This is signed by the trusted certificate authority.


Notes:
1. An OSCP responder is a much better approach to CRLs but I did not configure it. 
2. configs/ folder has a sample Openssl Config used in the project to generate certificates. 
3. No hardware security module used here. The keys are protected with passphrases and file permissions.


