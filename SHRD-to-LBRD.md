# SHRD to LBRD

There will be two events when Shardus token (SHRD) holders can obtain Liberdus coins (LBRD). The first will be after the excess SHRD is burned and the Liberdus main network is launched. The second will be 10 years later after the SHRD contract is frozen. The following procedure is used to obtain LBRD.

* A snapshot of the SHRD addresses and balances will be taken at a particular Ethereum block. For the first event the snapshot block will be the block after the block containing the transaction to burn excess SHRD. For the second event the snapshot block will be the block after the block containing the transaction to freeze the SHRD contract.
* When the Liberdus network is created a special address with no private key contains 1:1 LBRD for each SHRD after the excess SHRD is burned.
* The Liberdus network will support a claim transaction which can be used to prove ownership of a SHRD and LBRD address to transfer LBRD from the special address to the specified LBRD address. The amount transferred is based on the balance in the SHRD address at the snapshot block. All nodes will have a copy of the snapshot database, to determine the balance in the SHRD addresses.
* The Liberdus web and mobile client will allow users to create and submit a claim transaction to the Liberdus network.