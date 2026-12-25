## LEARNING LOG ##

- Root cert error 79 : had no CA:TRUE --> had to recertify the root certificate to change it
- Hash must come from a trusted source and comparison must be done using sha256sum -c <file>
- Before signing, check if 
  The requester is authorised to request the signing
  The approval is present from an authorised approver 
  The artifact acme from the tusted pipeline, with proper ID
  THe signing purpose matches the ceryificate profile
  Timestamp is present
- If there is any mismatches, escalate!!




