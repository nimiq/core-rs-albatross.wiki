Blocks are composed of the header, the extrinsics and the justification.

* The header contains data that is necessary for synchronization, plus commitments to accumulators (i.e. for the extrinsics and the state).
* The extrinsics are all the data that is to be input into the state transition function.
* The justification contains the information necessary to make the block valid according to the consensus rules.

## Macro blocks
### Header
* Version [16-bit unsigned integer]: The current version of the block format,
* Block number [32-bit unsigned integer]: The number of the current block,
* View number [32-bit unsigned integer]: The view number of the current block,
* Parent hash [256-bit Blake2b hash]: The hash of the previous block header,
* Parent macro hash [256-bit Blake2b hash]: The hash of the previous macro block header,
* Timestamp [64-bit unsigned integer]: An Unix timestamp,
* Random Seed [BLS signature]: The random seed for the current block,
* State root [256-bit Blake2b hash]: The root of a Merkle tree over the current state,
* Extrinsics root [256-bit Blake2b hash]: The root of a Merkle tree over the extrinsics included in this block,
* Transactions root [256-bit Blake2b hash]: The root of a Merkle tree over all transactions from the previous epoch,
* Validators [Validator slots]: The list of the validator slots information for the new epoch.
### Justification

    

   