## Brief bitjoe algo description:

suppose Alice knows transactionLocation and wants to give it to Bob. 
Alice creates a locker where she puts transactionLocation. This locker is only known to Alice and Bob.
Process starts with a transaction's hash stored on blockchain.

`sharedSecret = ECC_ADD(AlicePrivateKey, BobPublicKey)`

`locker = encrypt(hash, sharedSecret)`

`contents = encrypt(transactionLocation, sharedSecret)`

REST request: `keeper?key={locker}&value={contents}`

This arrangement with dereferencing via a locker allows to add more participants to a transaction later on. Suppose you need to add access to your accountant, a guarantor, a mediator, etc.

P.S. sharedSecret is derived from public and private keys of Bob and Alice using ECC Math, ECC_ADD(AlicePrivateKey, BobPublicKey) = ECC_ADD(BobPrivateKey, AlicePublicKey)