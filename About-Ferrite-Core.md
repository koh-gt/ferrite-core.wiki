`From pages 3 and 4 of Ferrite Core Whitepaper - under review`

## What is Ferrite coin?
_Ferrite is a proposal to optimize the transaction speed of peer-to-peer electronic cash systems. It eliminates the need for a trusted third party and is able to solve the problem of double-spending through the use of digital signatures and a proof-of-work mechanism using hashing algorithms such as SHA-256 and Scrypt similar to those used in Bitcoin and Litecoin to create an ongoing chain of immutable timestamped transactions. The longest chain enerated by the nodes with the largest pool of mining hashrate is seen as evidence of the sequence of events. The network requires minimal structure, with messages being broadcast on a best-effort basis and nodes being able to join and leave the network at will. In addition, features such as MWEB protocol allows for the untraceable and anonymous transactions of coins by shuffling and merging transactions. Messaging layers such as Ferritext can also be implemented on-chain to distribute and synchronise complete backups of chat histories, allowing for an uncensorable text messaging system backed by all users._

## Design Of Ferrite
**Utilitarian**<br>
Common metal intended to be used as "bad money" under [Gresham's Law](https://en.wikipedia.org/wiki/Gresham%27s_law).<br>

**Anonymous transactions**<br>
Ferrite has implemented MimbleWimble (MWEB) from Litecoin and Monero for better anonymity of coins. This also prevents coins from being tainted or sanctioned in any particular address, ensuring that every coin is equivalent and fungible. 

**Plentiful yet rare supply**<br>
Ferrite is the base metal to Litecoin's silver and Bitcoin's gold. <br>
Total supply is 60.22m which is ~3x larger than Bitcoin's 21m but smaller than Litecoin's 84m.<br>

**Practical**<br>
Block time of 60 seconds where block latency is negligible yet transactions are confirmed fast. New DGWv3 DAA implemented from Dash, inspired by Dogecoin allows for stable block times even with heavily.<br>
A scalable block size allows for processing larger amounts of transactions each block. <br>

## Why create another altcoin?<br>
Most coins have overly inflated prices and therefore a high barrier to entry.<br>
A desire to create a faster, better coin which addresses the challenges brought about by low confirmation times.<br>
To learn and experiment with cryptocurrency without worrying about the finances.<br>
To create another coin with a fair start and zero [premine](https://coinmarketcap.com/alexandria/glossary/pre-mine).<br>

**How is funding raised without a premine/instamine? What is in it for you?**<br>
A premine/instamine is not necessary to obtain a large holding. As the first person to start this coin, I have the benefit of being the earliest to collect coins while the cost is low at an early stage.<br>
When a coin is newly listed, most users will sell their coins to obtain revenue, reducing the price. A large stash can then be obtained without resorting to premining.<br>

## Scalability
_Ferrite is a decentralized digital currency that aims to provide faster, more efficient and secure transactions compared to existing cryptocurrencies. With a block size of 4MB, Ferrite is capable of processing larger amounts of transactions in less time, with an average block time of just 1 minute. Additionally, Ferrite has implemented Segregated Witness (SegWit) and Taproot technology from upstream Bitcoin development for scalability, as well as MWEB from Litecoin for the anonymity and privacy of transactions. 

Segwit transactions that have only Segwit transaction output spending are no longer vulnerable to malleability in which OpenSSL has not enforced the exact integrity of transaction signatures. 

With its combination of fast transactions, large block sizes, anonymity and high levels of security and decentralization, Ferrite Coin aims to provide a valuable improvement to traditional cryptocurrencies._

## Difficulty algorithm hardfork
Ferrite will be undergoing a switch in Difficulty Adjustment Algorithm (DAA) effective as of height 250,000. This change in DAA is reflected in the hardfork version **v3.0.0**. All versions after v3.0.0 will not be effected. Late upgraders will not lose their coins. Their coins on the Ferrite chain will be spendable once porting the wallet over to any wallet newer than v3.0.0.



## References:
[Gresham's law – economics](http://www.britannica.com/topic/Greshams-law). Encyclopædia Britannica.  <br>
[Litecoin Whitepaper](https://whitepaper.io/coin/litecoin). Litecoin Foundation.  <br>
["Gresham's Law"](http://www.investopedia.com/terms/g/greshams-law.asp). Investopedia, Robert C. Kelly.  <br>
["Premining"](https://www.investopedia.com/terms/p/premining.asp). Investopedia, Adam Hayes. <br>

## Transaction reports:
[Ferrite20230318graphs.pdf](https://github.com/koh-gt/ferrite-core/files/11544653/Ferrite20230318graphs.pdf)
 



![ferrite-core-main-512px](https://user-images.githubusercontent.com/101822992/225708156-1928d279-5870-44fb-99c6-8ffa5d603ffc.png)


> It has often struck our notice that the course our city runs<br>
Is the same towards men and money. She has true and worthy sons:<br>
She has good and ancient silver, she has good and recent gold.<br>
These are coins untouched with alloys; everywhere their fame is told;<br>
Not all Hellas holds their equal, not all Barbary far and near.<br>
Gold or silver, each well minted, tested each and ringing clear.<br>
Yet, we never use them! Others always pass from hand to hand.<br>
Sorry brass just struck last week and branded with a wretched brand.<br>
So with men we know for upright, blameless lives and noble names.<br>
Trained in music and palaestra, freemen's choirs and freemen's games,<br>
These we spurn for men of brass... <br>

The Frogs <br>
by Aristophanes (405 B.C.E.)



