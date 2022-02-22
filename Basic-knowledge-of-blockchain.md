# What is a blockchain?

What is a blockchain? This might be the first problem one may want to know when it comes to blockchain. The word "blockchain", can be easily interpreted as "a chain of blocks". But what are blocks? Why and how are they chained together?

## Blocks and chain

Blocks are a set of information, which is organized in order. Each block usually contains the block header (a cryptographic hash of the previous block, a timestamp, etc.) and the block body (transaction data). As each block contains the information of the previous block, a chain is formed. Tampering an existing block will require the modification of all the following blocks. Due to the cryptographic features of the hash function, this is hard, even impossible.

![image](https://user-images.githubusercontent.com/42127959/154884906-a3ca0d37-8ba6-4238-b433-e83182fe1f8f.png)

Here is a definition from [Wikipedia](https://en.wikipedia.org/wiki/Blockchain): A blockchain is a growing list of records, called blocks, that are linked together using cryptography. Generally speaking, a blockchain is an immutable transaction ledger, which is specially organized and maintained by a group of distributedly-networked peer nodes.

## Distributed consensus

Since the blockchain is stored by distributedly-networked peer nodes, it is important that most of the nodes agree with the same contents of the existing blockchain and maintained an identical copy. It is also of vital importance to decide the content of a newly published block. The nodes compete for the right to publish a new block, which is known as mining. Such a process is called mining because the node that published a new block can get a certain amount of Bitcoin as a reward. This is the only way that a Bitcoin can be generated, thus appealing to the miners. Due to the unique characteristics of the hash function, the mining process, i.e., finding a hash value that falls within a pre-specified range, can only be accomplished by repeatedly calculating the hash value of different **nonce** values. As there is no shortcut, this found nonce is regarded as proof of work. Such a process is simple but consumes a lot of energy and computational power.

## Hash function

The cryptographic hash of the previous block contained in the block header is one of the key reasons that blockchain is considered to be immutable and [secure by design](https://en.wikipedia.org/wiki/Secure_by_design). A group of commonly used [cryptographic hash functions](https://en.wikipedia.org/wiki/Cryptographic_hash_function) is [Secure Hash Algorithm 2 (SHA-2)](https://en.wikipedia.org/wiki/SHA-2). The hash function to be used in a blockchain should have the following features.

1. Collision resistance: it is hard to find (x, y) which satisfies x!=y and H(x)=H(y).
2. Hiding: given x and H(), it is easy to get H(x); given H(x) and H(), it is hard to get x.
3. Puzzle friendly: it is hard/impossible to predict or calculate H(x) for a given x. This ensures that for the desired hash value H(x), x can only be obtained by trying different values, instead of calculation.

In the following discussion, we will take SHA-256, which is Bitcoin's choice, as an example.

## Hash pointer

The first benefit of using such hash functions is keeping the ledger secure. As a distributedly stored transaction ledger, blockchain records are not unalterable. Different nodes can claim to have different versions of the ledger, and there is no guarantee that all the nodes are honest. For blockchains like Bitcoin, it is allowed for forks to exist. It seems easy to add money to one's cryptocurrency wallet, by simply modifying a previous transaction record. However, this is untrue. By definition, the main chain is the longest series of valid blocks from the genesis block. Let's see why it is almost impossible.

By definition, the main chain is the longest series of valid blocks from the genesis block. As mentioned above, the hash value of the previous block is saved in the block header, as a hash pointer. With the characteristic of collision resistance, if one block is modified, its hash value will also change. Thus, all the following blocks will need to be modified consequently, otherwise, the hash pointers in the block header will be incorrect and all subsequent blocks will be regarded as invalid.

How difficult it is to tamper with one block and alter the subsequent blocks accordingly? It is almost impossible. Let's assume that a dishonest node wants to modify a transaction recorded in the block which is ***n*** blocks earlier than the latest published block. This means that the dishonest node needs to publish ***n*** more blocks than all other nodes in the network. Noted that in the case of using SHA-256, the time to find the desired hash value follows an exponential distribution, i.e., it is independent of the time already spent. Therefore, there is no promise that how much time one needs to find the desired hash value and thereby publish a new valid block. Even the difficulty level remains unchanged, this task is only statistically possible when more than 50% of the computational power is owned by the dishonest node, which is against the principle of the distributed system.

In conclusion, the transaction record written in a block is almost impossible to be modified, as long as most (>50%) of the computational power is owned by honest parties. When using Bitcoin, a transaction is usually regarded to be immutable when there exist more than 6 blocks between the block that records the transaction and the latest block. This process usually takes around 60 minutes since Bitcoin is designed to have a new block published around every 10 minutes.

## Merkle tree and Merkle proof

Another benefit brought by the usage of the hash pointer is the ability to verify a transaction with conventional devices. Note that there exist two types of nodes in the Bitcoin blockchain network.

* [Light node](https://en.bitcoin.it/wiki/Lightweight_node): A light Node does not download the complete blockchain. Instead, it downloads the block headers only to validate the authenticity of the transactions. Because of this reason light nodes are easy to maintain and run. Lightweight nodes use a method called Simрlifiеd рауmеnt vеrifiсаtiоn (SPV) to verify transactions. 
* [Full node](https://en.bitcoin.it/wiki/Full_node): Full nodes download every block and transaction and check them against Bitcoin's consensus rules. If a transaction or block violates the consensus rules, then it is absolutely rejected, even if every other node on the network thinks that it is valid. This is one of the most important characteristics of full nodes: they do what's right no matter what.

The light node is easy to deploy and use, while it requires assistance from a full node to verify a transaction. To check whether the target transaction is written in the blockchain (or say a specific block), the light node requests the full node to return a Merkle proof, which is a group of the hash values, and thereby it can complete the verification locally.

![image](https://user-images.githubusercontent.com/42127959/154913170-4cd9210b-2b15-4a45-906b-185e6b9484e7.png)

As shown in the above figure, the transaction **tx** highlighted in yellow is the target transaction to be verified. The hash values in red are the values obtained from the full node. The light node calculates the hash value of the target transaction, then stacks it with the hash value of the next transaction (from the full node), and then calculates the hash value of the stacked hash values. Such a process forms a so-called Merkle tree and it will finally reach a single hash value called the Merkle root. The Merkle root is part of the block header, which is stored in the light node. Thus, the calculated value and the stored value can be compared to check whether the target transaction exists in the blockchain. This verification process is called the Merkle proof.

## Types of blockchain

There are mainly four [types of blockchain](https://en.wikipedia.org/wiki/Blockchain#Types).

1. Public blockchains: Public blockchains have no access restrictions, thus also known as permissionless blockchains. Permissionless blockchains allow any user to pseudo-anonymously join the blockchain network and all the users share the same rights of accessing the blockchain network. Usually, such networks offer economic incentives for those who secure them and utilize some type of a Proof of Stake or Proof of Work algorithm. The most widely recognized public blockchains are [Bitcoin](https://en.wikipedia.org/wiki/Bitcoin) and [Ethereum](https://en.wikipedia.org/wiki/Ethereum).
2. Private blockchains: Private blockchains are also known as permissioned blockchains. The access and rights of the nodes might be restricted and there exists a central authority. The identities of the users of a permissioned blockchain are known to the other users of that permissioned blockchain.
3. Consortium blockchains: Consortium blockchains are permissioned blockchains governed by a group of organizations, rather than one entity, as in the case of the private blockchain. 
4. Hybrid blockchains: Hybrid blockchains are blockchains that are controlled by a single organization, but with a level of oversight performed by the public blockchain, which is required to perform certain transaction validations.

![image](https://user-images.githubusercontent.com/42127959/154930969-3dc3f102-f18c-433d-a740-3f33e4e41d62.png)

# Why Heyperledger Fabric

It is worth mentioning that public blockchains are more secure than private blockchains from the perspective of distributed systems. This is because there are more nodes to validate the transactions in a public blockchain network and it is more difficult for the dishonest nodes to collude. The existence of a central authority also makes the permissioned blockchains more prone to traditional hacking vulnerabilities. However, pros come with cons. The efficiency (mainly referring to the throughput) of the public blockchain networks is usually lower. Furthermore, in many scenarios, the identity of the participants of a transaction must be known by other entities. For example, when applying blockchain technology in the power system to record the greenhouse gas emission or electricity generation of an entity, the identity of the entity should be known by the transmission/distribution system operator. Otherwise, the anonymous operation might threaten the safety of the power system.

To be implemented in power systems, the blockchain platform might face the following requirements:

* Identifiable participants
* Permissioned network
* High transaction throughput
* Low transaction confirmation time
* Data privacy

;testing the comment

The first two requirements mainly come from the security concern of the power system. The other requirements are case dependent