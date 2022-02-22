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

Although some permissionless blockchains have been adopted to satisfy the abovementioned requirements, Hyperledger Fabric is a blockchain platform designed for use in such context.

