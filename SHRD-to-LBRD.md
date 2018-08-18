# SHRD to LBRD

There will be two events when Shardus Token (ST) holders can obtain Liberdus Coins (LC). The first will be after the excess ST is burned and the Liberdus main network is launched. The second will be 10 years later at which time the ST contract is frozen. The following procedure is used to obtain LC.

* A snapshot of the ST addresses and balances will be taken at a particular Ethereum block. For the first event the snapshot block will be the block after the block containing the transaction to burn excess ST. For the second event the snapshot block will be the block after the block containing the transaction to freeze the ST contract.
* When the Liberdus network is created a special address with no private key contains 1.1 (one point one) LC for each ST after the excess ST is burned.
* The Liberdus network will support a claim transaction which can be used to prove ownership of a ST and LC address to transfer LC from the special address to the specified LC address. The amount transferred is based on the balance in the ST address at the snapshot block.
* The Liberdus web and mobile client will allow users to create and submit a claim transaction to the Liberdus network.
* A copy of the snapshot database is provided to all nodes via a special broadcast transaction signed by the developers. The transaction contains the link to the snapshot database and the hash of the database. All nodes will download this database and add it to the network state. The database will be used it to determine the balance in the ST addresses.
* A special broadcast transaction will occur for each of the two times a snapshot database needs to be given to the network.