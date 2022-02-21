# Introduction
This page will introduce some basic knowledge that is essential to understanding the other parts of the tutorial.

# What is a blockchain?

What is a blockchain? This might be the first problem one may want to know when it comes to blockchain. The word "blockchain", can be easily interpreted as "a chain of blocks". But what are blocks? Why and how are they chained together?

## Blocks and chain

Blocks are a set of information, which is organized in order. Each block usually contains the block header (a cryptographic hash of the previous block, a timestamp, etc.) and the block body (transaction data). As each block contains the information of the previous block, a chain is formed. Tampering an existing block will require the modification of all the following blocks. Due to the cryptographic features of the hash function, this is hard, even impossible.

![image](https://user-images.githubusercontent.com/42127959/154884906-a3ca0d37-8ba6-4238-b433-e83182fe1f8f.png)

Here is a definition from [Wikipedia](https://en.wikipedia.org/wiki/Blockchain): A blockchain is a growing list of records, called blocks, that are linked together using cryptography. Generally speaking, a blockchain is an immutable transaction ledger, which is specially organized and maintained by a group of distributedly-networked peer nodes.

## Hash function

The cryptographic hash of the previous block contained in the block header is one of the key reasons that blockchain is considered to be immutable and [secure by design](https://en.wikipedia.org/wiki/Secure_by_design). A group of commonly used [cryptographic hash functions](https://en.wikipedia.org/wiki/Cryptographic_hash_function) is [Secure Hash Algorithm 2 (SHA-2)](https://en.wikipedia.org/wiki/SHA-2). The hash function to be used in a blockchain should have the following features.

1. Collision resistance: it is hard to find (x, y) which satisfy x!=y and H(x)=H(y).
2. Hiding: given x and H(), it is easy to get H(x); given H(x) and H(), it is hard to get x.
3. Puzzle friendly: it is hard to predict H(x) for a given x. This ensures that in the mining process, the desire Hash value can only be obtained from trying different values, which consists of the proof of work (PoW) mechanism.

## Hash pointer, merkle tree and merkle proof
