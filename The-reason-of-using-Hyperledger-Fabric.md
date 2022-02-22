# Why Heyperledger Fabric

## Permissionless VS. Permissioned
It is worth mentioning that public blockchains are more secure than private blockchains from the perspective of distributed systems. This is because there are more nodes to validate the transactions in a public blockchain network and it is more difficult for the dishonest nodes to collude. The existence of a central authority also makes the permissioned blockchains more prone to traditional hacking vulnerabilities. However, pros come with cons. The efficiency (mainly referring to the throughput) of the public blockchain networks is usually lower. Furthermore, in many scenarios, the identity of the participants of a transaction must be known by other entities. For example, when applying blockchain technology in the power system to record the greenhouse gas emission or electricity generation of an entity, the identity of the entity should be known by the transmission/distribution system operator. Otherwise, the anonymous operation might threaten the safety of the power system.

## Requirements from the power system

To be implemented in power systems, the blockchain platform might face the following requirements:

* Identifiable participants
* Permissioned network
* High transaction throughput
* Low transaction confirmation time
* Data privacy

The first two requirements mainly come from the security concern of the power system. For example, the customers would like to know where their electricity comes from when green electricity is being traded. The system operator would also like to know the spatial information of the participants buying/selling energy, thereby they can check whether the power flow constraints will be violated. The other requirements are case-dependent. For example, when applied in a real-time energy market, there might be several transactions trading the same product sequentially but within a short period of time. This requires each transaction to be confirmed and recorded as quickly as possible, thus requiring high throughput and low latency. When the blockchain is used in a distributedly cleared market, the calculation of the market-clearing result might utilize the smart contract of the blockchain. However, the privacy of the information used during the calculation is critical to the customers. Therefore, private data transmission could be a key issue to solve.

## Hyperledger Fabric

Although some permissionless blockchains have been adopted to satisfy the abovementioned requirements, Hyperledger Fabric is a blockchain platform designed for use in such context. Some of the advantages of Hyperledger Fabric are summarized below.

* Modular and configurable
* Support smart contracts written with the general-purpose programming languages
* Permissioned, which allows the participants that might not fully trust each other to trade under a governance model
* Pluggable consensus protocols, which can be flexibly customized according to the use cases
* Do not rely on a native cryptocurrency and avoid the mining process. Thus the cost is almost the same as implementing other distributed systems
* Privacy and confidentiality

### [Modularity](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html#modularity)

At a high level, Fabric is comprised of the following modular components:

* A pluggable ordering service establishes consensus on the order of transactions and then broadcasts blocks to peers.
* A pluggable membership service provider is responsible for associating entities in the network with cryptographic identities.
* An optional peer-to-peer gossip service disseminates blocks outputted by ordering service to other peers.
* Smart contracts (“chaincode”) run within a container environment (e.g. Docker) for isolation. They can be written in standard programming languages but do not have direct access to the ledger state.
* The ledger can be configured to support a variety of DBMSs.
* A pluggable endorsement and validation policy enforcement that can be independently configured per application.

### [Permissioned blockchain](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html#permissioned-vs-permissionless-blockchains)

Hyperledger Fabric is a permissioned blockchain that is operated amongst a group of known, identified, and even vetted participants. Thus, even though the participants might not fully trust each other, a certain degree of trust can be reached. By relying on the identities of the participants, a permissioned blockchain can use more traditional crash fault-tolerant (CFT) or byzantine fault-tolerant (BFT) consensus protocols that do not require costly mining.

Another benefit brought by the known identity is the decrease of the risk level. The malicious modifications of the blockchain network (smart contract, network configuration, etc.) are recorded on the blockchain and can be traced back to the guilty parties.

### [Smart Contracts](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html#smart-contracts)

A smart contract is the business logic of a blockchain, which is agreed upon and trusted by the peers in the network. "Chaincode" is another term that is frequently used in Fabric, which refers to a set of smart contracts that are installed for one blockchain. In many cases, one blockchain only has one smart contract deployed for it, thereby the term "chaincode" can be regarded as equivalent to the term "smart contract".

There are three key points that apply to smart contracts, especially when applied to a platform:

* many smart contracts run concurrently in the network,
* they may be deployed dynamically (in many cases by anyone), and
* application code should be treated as untrusted, potentially even malicious.

Virtually, existing blockchain technologies follow an order-execute architecture.

* The consensus protocol validates and orders transactions then propagates them to all peer nodes
* Each peer then executes the transactions sequentially

Such architecture requires the smart contract to be deterministic. Thus, many blockchain platforms require the smart contract to be written in a domain-specific language, which significantly hinders the widespread of blockchains.

A new [execute-order-validate architecture](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html#a-new-approach) is developed by Hyperledger Fabric.

* Some peer node (according to the endorsement policy) executes a transaction and check its correctness, thereby endorsing it
* Orderer node order transactions via a (pluggable) consensus protocol
* All peer nodes validate transactions against an application-specific endorsement policy before committing them to the ledger

The key to realizing this architecture is an application-specific endorsement policy specifying which peer nodes, or how many of them, need to vouch for the correct execution of a given smart contract. This first phase also eliminates any non-determinism, as inconsistent results can be filtered out before ordering.

### [Pluggable Consensus](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html#pluggable-consensus)

The ordering of transactions is delegated to a modular component for consensus that is logically decoupled from the peers that execute transactions and maintain the ledger. Specifically, the ordering service. Since consensus is modular, its implementation can be tailored to the trust assumption of a particular deployment or solution. This modular architecture allows the platform to rely on well-established toolkits for CFT (crash fault-tolerant) or BFT (byzantine fault-tolerant) ordering.

