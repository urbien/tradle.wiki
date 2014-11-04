This is a starting point for a set of wiki pages that hopefully will be written soon by the tradle community. 

We're structuring tradle as a number of open source repositories: 

1. http://github.com/urbien/bitjoe, see also [bitjoe wiki](https://github.com/urbien/tradle/wiki/Bitjoe)
2. http://github.com/urbien/bitkeeper, see also [bitkeeper wiki](https://github.com/urbien/tradle/wiki/Bitkeeper)
3. http://github.com/urbien/urbini, a mobile web framework that helps us create nice UI for our apps. We have worked on it for over a year and you are welcome to use it in your blockchain apps. You can see a working a demo of an IFFTT-style [inventory replenishing sample blockchain app](http://tradle.io/app/Restaurant), that uses Urbini. We [pre-recorded a video](https://www.youtube.com/watch?v=afSppZiCBAI) for this app to show you how it works.
4. https://github.com/urbien/bitloader, see also [bitloader wiki](https://github.com/urbien/tradle/wiki/Bitloader). This is a sample loader from a chain into an application-specific DB. This sample loads into a Web Database (which we developed in our prior startup). You can fork this variant of bitloader to load into your own DB, like MySQL, NoSQL, etc.

bitjoe is the server that is supposed to be be run by every business (or by an average Joe). It is a gateway to the Tradle's extended blockchain network. It receives a transaction via a RESTful request, and sends this transaction's hash to the bitcoin network and sends the transaction body to the bitkeeper network. In the future transactions will be packed into sidechain blocks and only the block hash will go to bitcoin blockchain. We often use the term chain to mean a bitcoin chain extended with this new ability to store any kind of transactions. This chain is shared between businesses and people, which opens up opportunities for new unseen before apps.

bitkeeper is a server that is run by those who want to make money on fees for security hosting business transactions on the open network. Bitkeeper uses distributed file system tech to perform its job and is run on a keeperchain, which is a sidechain of the bitcoin's blockhain.