# RatticDB and Encryption
One of the most controversial decisions that we made in implementing RatticDB was the decision not to include any application level encryption. There are several reasons behind the decision, but ultimately it is because RatticDB is built to be 'Password Lifecycle Management' and not simply a 'Password Storage Engine'. RatticDB aims to help you keep track of what passwords need to be changed and when.

## Static Key Encryption
We could add a configuration option in RatticDB that causes the password fields to all be stored encrypted in the database. RatticDB would decrypt the password field using the key before it sends them to the user. More fields could be included for more security, however each field you include cannot be indexed by the database. If you need to search across one of the encrypted fields you need to get every row, decrypt in in the application and check for matches. Needless to say this has the characteristics to be an expensive operation.

Other issues also arise:
* This doesn't protect against a compromise of the machine as the key can be found in the application settings, or python can be used to import RatticDB's own libraries and force it to decrypt the password.
* Since RatticDB would be able to decrypt the password, a security flaw inside RatticDB would have access to the decrpyted passwords anyway.
* The complexity of RatticDB is increased with little benefit.

## Host Proof Encryption
Host proof involves encrypting the passwords before they are sent to the RatticDB server in such a way that the server does not know how to decrypt it. In theory this prevents

**TODO**