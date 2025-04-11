## Guests - Not Authenticated
- Guest can see public profiles, locations and interests.

Authorisation:
- Read public data
- Public Guest Profiles --> Join ?
- Edit ? 
- Chat ?

## Email - Magic Links
- User created when email verified
- User Login via Magic Link

Authorisation:
- Read + Write public data

Not used for key pair generation

## Passkey
- Login
- Creates key pair (Private key only client side)

## GunDB
- Creates key pair (Private key only client side) - Can we reuse Passkeys key pairs?

Authorisation:
- Read + Write public data ??
- Create + Read + Write private data (encryption)


# User Flows - OnBoarding

Guest -> GunDB : Anonymous + Encryption: Encrypted Keypair, Access via Password (Access via Passkey)

Guest -> Email verification : Verified (User on Server)

Guest -> Passkey: Private Key in KeyStore, Access via Fingerprint




