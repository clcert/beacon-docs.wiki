# True Random Number Generator (TRNG)


# Hardware Security Module (HSM)

## Create new KeyPair in HSM
```
$ cd beacon-docker/generator-combiner
$ source venv/bin/activate
(venv) $ python hsm_generate_keypair.py -s [TOKEN_SLOT] -u [USER_PIN] -k [KEY_LABEL] -p /usr/safenet/lunaclient/lib/libCryptoki2_64.so
```
The public key .pem file will be saved in `~/beacon-docker/generator-combiner/public-[KEY_LABEL].pem`

Current available slots:
- `TOKEN_SLOT` = 3 (user slot)
- `USER_PIN` = password for `co` role

## How to delete a KeyPair in HSM
Using ckdemo, a tool provided by lunaclient
```
$ /usr/safenet/lunaclient/bin/ckdemo
Enter your choice : 1  (Open Session)
Select a slot: [TOKEN_SLOT]

Enter your choice : 3  (Login)
Partition SO      [0]
Crypto Officer    [1]
Crypto User       [2]: 1
Enter PIN            : [USER_PIN]

Enter your choice : 22  (Destroy Object)
Select object to destroy (0 to list available objects) : 0
Select object to destroy (0 to list available objects) : [PUBLIC_KEY_TO_DELETE_HANDLE]

Enter your choice : 22  (Destroy Object)
Select object to destroy (0 to list available objects) : [PRIVATE_KEY_TO_DELETE_HANDLE]

Enter your choice : 0  (Exit)
```

(Optional) Remove public key .pem file

`$ rm ~/beacon-docker/generator-combiner/public-[KEY_LABEL].pem`

## Create a CSR (Certificate Signing Request)
Using CMU (Certificate Management Utility), a tool provided by lunaclient.
```
$ cd ~
$ /usr/safenet/lunaclient/bin/cmu requestcertificate
Follow the instructions
```
Use the same values as described before to generate keypair.
The request certificate will be saved in `~/[outputFile]` (use extension .req)

## Create a Self Signed Certificate
1. Generate certificate using CMU (Certificate Management Utility), a tool provided by lunaclient.
```
$ cd ~
$ /usr/safenet/lunaclient/bin/cmu selfsigncertificate
Follow the instructions
```
2. Export certificate
```
$ cd ~
$ /usr/safenet/lunaclient/bin/cmu export
Follow the instructions
```
