To validate the "Total Supply Actual" given in the [Distribution Report](Distribution-Report) against the [Ethereum contract](Contract) do the following.

* Use the etherscan.io website which lets you explore the Ethereum network transactions and view token transfers.
* Enter "Unblocked Ledger" in the search box and go to the contract page.
* Click on the "Holders" tab. The first address on this page holds all the undistributed tokens. The undistributed tokens on this address will be burned before the main-net is launched. The address is 0x19caf17b4ea9f8dd9b5e8f17ab0c3c10f132691d
* Subtract the quantity held by the first address from 1 billion. Like: 1000000000 - 993411648.8
* Check that this amount matches the amount listed in the "Total Supply Actual" column for the most current month.
* At the beginning of the month the numbers may not match for a few days while tokens are being distributed for previous month expenses and the report has not been updated yet.
