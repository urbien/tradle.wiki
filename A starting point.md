This is a starting point for a set of wiki pages that hopefully will be written soon by the tradle community. 

We're structuring tradle as a number of open source repositories: 

1. http://github.com/urbien/bitjoe, see also [bitjoe wiki](https://github.com/urbien/tradle/wiki/Bitjoe)
2. http://github.com/urbien/bitkeeper, see also [bitkeeper wiki](https://github.com/urbien/tradle/wiki/Keeperchain)
3. We will later use our mobile web client framework http://github.com/urbien/urbini for a nice UI.
4. Once we lay out the trust-less business transactions network, we will be able to plug in the code for distributed business networks, which we developed for our previous startup, and for which Tradle owns all the IP. 

bitjoe is the server that will be run by every business (or by an average Joe), and is a gateway to the Tradle network. It receives a transaction via the RESTful request, sends this transaction's hash to the bitcoin network and sends the transaction body to the bitkeeper network. This creates a shared chain between businesses and is a master source of transactional data.

bitkeeper is a server that is run by those who want to make money on fees for security hosting business transactions on the open network. Bitkeeper uses distributed file system tech to perform its job and is run on a keeperchain, which is a sidechain of the bitcoin's blockhain.