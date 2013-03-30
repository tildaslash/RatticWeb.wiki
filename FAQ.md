# Frequently Asked Questions
## Why is there no encryption?
Early on we decided to eliminate the complexity involved with encrypting passwords in the database on a per-row or per column method. Ultimately doing it this way would have crippled the ability to search, increased the complexity of the codebase and not gained much. This is especially true if you try to store the encryption keys on the users machine and not the server. Eventually we came to the conclusion that it was best to insist that users install their database on an encrypted volume.

## What about encryption to the client?
We recommend that users install the server in such a way that it will only serve pages over HTTPS. This makes sure that the passwords are not visible to anyone while in transit, it also ensures that they have not changed in transit.