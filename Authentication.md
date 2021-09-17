An User is authenticated by below methods
- Username/Password
- Hardware tokens: 2FA
- SMS confirmation
- E-Mail confirmation
- Biometrics: Fingerprint | FaceId
- etc.


## Subject
- The username is a representation of the subject, and **phone** or **email** also can on behalf of a subject.
- **phone** or **email** can be unique and remembered easily.
- Sometimes **Subject** may be anonymous, we can not identifier it by **phone** or **email** as usual, just through **OAuth2** or others channals

subject often be authenticated by below methods

## Username/Password
- password is a secret key in human's brain, but people often forget it.
- The flow of retrieving the password is complicated.
- password need complex enough to secure.
  

## Hardware token
- 2FA device, such as 'google authenticator', 'MS Authenticator'
- hash algorithm based to ensure same value at same time
- dynamic token and changed in 30

## SMS & Email confirmation
- mobile phone 
- email address
- dynamic token transport by channal

## Biometrics
- Fingerprint 
- FaceID
- not easy to steal
- hardware based, Cryptographic algorithms based
- communitcate by FIDO protocal






