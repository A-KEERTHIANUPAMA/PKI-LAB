## TICKET LOG ##

PSR-101 --> NEW TLS CERIFICATE FOR app.lab.local (Test)
- Checks : CSR Verified (SHA256), No private key was found inside, SAN app.lab.local - matches with the lab CA
- Action : Issued certificate with serial no. 1000 with server_cert profile
- Validity : 13/12/2026 to 23/03/2027
- Verification : certificate fields inspected 
 
PSR-102 --> RENEWAL FOR app.lab.local
- Action : Requester generated a new key (first2.key) and CSR; now issued a certificate for thsi new key having serial 1001
- Validity : Expires 20/12/2027
- Verification : Done
(old certificate stays valid until expiry or revocation)

PSR-103 --> REVOCATION FOR A COMPROMISED PRIVATE KEY
- Action : Key compromised and the issue must be escalated to higher authority. Revoked serial 1000 (first.crt) on 21/12/2026
and CRL published on the same date
- Verification : the old certicate is now revoked "r" 

----- ISSUES ENCOUNTERED: 
1. generated rootcertificate without CA: TRUE option and inhibiting the very nature of the certificates.
   To solve this the certificate was re-certificate with the same key


