# Chapter 2: Literature Review

Chapter 1: Introduction focused on and discussed the problem statement, the scope of the project, and the limitations of the project. This section focuses on a literature review incorporating a comparative discussion of the existing systems and available technology, defining the terminology for the project, giving sufficient background for the project, and giving a solid foundation for the system built in the project.

## 2.1 Introduction

Blockchain technology is a decentralized infrastructure and distributed computing paradigm that has transformed information handling on the internet. Blockchain technology has been widely adopted in various industries, including finance, energy, healthcare, Internet-of-things (IoT), and cloud computing (Zibin, Huaimin, Hongning, and Shaoan (2018)). It enables secure transactions and data management without intermediaries like banks. It is a secure, transparent, immutable, and distributed digital database mechanism that enables information sharing and asset tracking among nodes in a peer-to-peer network  (Vadapalli, 2022).
 
In recent years, there has been an ongoing exploration of new consensus algorithms and enhancements to existing ones. Some emerging trends include adopting consensus algorithms prioritizing scalability, energy efficiency, and low transaction fees. Additionally, research is being conducted on consensus algorithms that address specific use cases, such as private and consortium blockchains, Internet-of-Things (IoT) networks, and cross-chain interoperability  (Fireship.IO, 2021).

In conclusion, blockchain technology and consensus algorithms have revolutionized various industries by providing secure, transparent, and decentralized solutions. While PoW, Practical Byzantine Fault Tolerance (PBFT), and (Proof-of-Stake) PoS are among the most widely used consensus algorithms, ongoing research and development aim to address their limitations and explore new approaches. The future of consensus algorithms will likely focus on scalability, energy efficiency, interoperability, and adapting to specific industry requirements (Kyungbaek and Giiang-Truong (2018)).

> "The blockchain does one thing: It replaces third-party trust with mathematical proof that something happened" – Adam Draper.

The following section will give a brief background of Blockchain, how it works, what consensus algorithms are, and different types of consensus algorithms.

## 2.2 Content

Firstly, this section overviews Blockchain and introduces some definitions used throughout the review. Secondly, the second part of this section is divided into two main subsections: proof-based consensus algorithms and vote-based consensus algorithms. Lastly, this section will discuss why other algorithms are used more than others, current trends, and possible future trends for consensus algorithms used in Blockchain.

### 2.2.1 Background

A blockchain system's purpose is to record transactions on a distributed ledger that are immutable, secure, and transparent (Bezuidenhout, Nel and Maritz (2023)). No central authority exercises control over participants in a blockchain system. Blockchain systems function on a peer-to-peer work, and a decentralized algorithmic trust is required for participants to agree on the correct final state of the Blockchain (Zhou, et al., 2019). (Pahlajani, Kshirsagar and Pachghare (2019)) claims that the Blockchain can be considered an advanced restorative record: each Block contains the date and time a record was made.

There are three types of blockchain systems. 
1. 	Public or Permission-less blockchain system (Gramoli, 2020), this blockchain network is public and allows for unrestricted participation by anybody. Most cryptocurrencies operate on a public blockchain managed by laws or consensus algorithms. 
2. 	In a private or permissioned blockchain system, organizations can restrict who has access to blockchain data using a private or permission blockchain  (Gramoli, 2020). For example, certain data sets can only be accessed by users given permission. An example is the Oracle Blockchain Platform  (Oracle Corporation, 2020).
3. 	A Federated or consortium blockchain (Gramoli, 2020) is a network where a predetermined group of nodes or a predetermined number of stakeholders tightly regulates the consensus process (mining process)  (Oracle Corporation, 2020).

The Blockchain is autonomous, straightforward, and secure. It can reduce costs and risks to companies, secure information, and transparent exchanges (Pahlajani, Kshirsagar, and Pachghare (2019))  concludes that companies can profit from this innovation. The main driving force behind blockchain technology is consensus algorithms.

Consensus algorithms are used for algorithmic trusts, such as PoW (Bezuidenhout, Nel, and Maritz (2023)). or PoS (Gramoli, 2020). In these instances, the designated block proposer is selected by an algorithm based on a random process. Blockchain systems allow participants to employ any strategy allowed by the consensus algorithm and, as such, can act with self-interest. This is currently the case with, for instance, Bitcoin mining. These self-interest strategies may have unintended or undesirable consequences, such as inefficient resources (Cruikshank, Ahmad, Johar, Durrani, and Asher (2021)).

Any node that wants to interact with the blockchain system first needs to initialize a transaction on the Blockchain (Wang, et al., 2019). This is done by first creating the transaction data. Each Transaction contains a blockchain address of the user initiating the (Bezuidenhout, Nel and Maritz (2023)). The address is the owner's public key in a public-key encryption scheme. Secondly, the transaction data is encrypted, creating a unique ID for the Transaction to identify the Transaction uniquely. Lastly, the encrypted data is locked or signed using the user's private key (Kyungbaek and Giiang-Truong (2018)).

This final step allows a proposer to verify that the rightful owner of the address signed the Transaction and that the transaction data has not been tampered with (Geeks for Geeks, 2019).

Transactions are propagated across the blockchain network and eventually recorded on the Blockchain (Kyungbaek and Giiang-Truong (2018)). The life circle of a transaction is depicted in Figure 2 1, Figure 2 2, and Figure 2 3 Illustrates how a transaction request is validated.

![image](https://github.com/RapsLepeli/Proof-of-Work-Implementation/assets/50484534/e7a8f479-85d3-4c88-8516-17b3802945ef)

```
Figure 2 1: Transaction life circle (Geeks for Geeks, 2019)
```

![image](https://github.com/RapsLepeli/Proof-of-Work-Implementation/assets/50484534/821ae23c-cf86-4102-b183-559fdd227352)

```
Figure 2 2: Verification (Kyungbaek and Giiang-Truong (2018)).
```
The most popular encryption and hashing algorithms include RSA, Elgamal, and Elliptic Curve Cryptography. These are public key cryptography schemes depicted in. Public key encryption helps with key generation, data encryption, decryption, message signature generation, and verification (Pahlajani, Kshirsagar and Pachghare (2019)). This enables the data transmitted on the internet to be confidential, temper-resistant, and publicly verifiable. Besides checking the sender's validity, the verifier must also check the validity of the Transaction as to whether the sender has enough money to send to the receiver. This work could be done by looking at the ledger, which holds information about every past successful Transaction (Bezuidenhout, Nel, and Maritz (2023)).

![image](https://github.com/RapsLepeli/Proof-of-Work-Implementation/assets/50484534/fddb5f64-1e9a-4c1b-a215-56da95821a1f)

```
Figure 2 3:Public Key Cryptography (Geeks for Geeks, 2019)
```

As mentioned before, the critical phenomenon giving rise to the name Blockchain is the chain of blocks, which connect sequentially to each other like a chain (Kyungbaek and Giiang-Truong (2018)). Each Block contains transactions, which are validated, as shown in  Figure 2 4, and some main entities inside the block header are described.

![image](https://github.com/RapsLepeli/Proof-of-Work-Implementation/assets/50484534/19be1563-991d-4c8f-b625-3a68ef1178a1)

``` 
Figure 2 4: An example of Blockchain (Kyungbaek & Giiang-Truong, 2018)
```

The most important fields include.
* 	Prev_Hash: A reference to the previous block hash. This links the current Block to the previous Block in the chain. This implies that if by any chance a block's hash is tempered with, all the preceding blocks' hashes will have to be recalculated.
* 	Timestamp: the time when the Block was found.
* 	Nonce: This field is used in PoW, which proves that a node that solved a mathematical problem has been paid for getting the right to append its Block to the chain.
* 	Tx_Root: A Merkle tree  root hash of all the transactions included in a block.
A general overview of the Blockchain is depicted in Figure 2 5.

![image](https://github.com/RapsLepeli/Proof-of-Work-Implementation/assets/50484534/69513d85-4f5b-4e43-b41d-1755a7eb7a91)

```
Figure 2 5: General Blockchain Data Structure (Geeks for Geeks, 2019)
```
### 2.2.2 Blockchain Consensus Algorithms

Consensus algorithms are fundamental components in distributed systems that ensure agreement among multiple nodes or participants (Kyungbaek and Giiang-Truong (2018)). The primary function of consensus algorithms is to enable these distributed nodes to reach a consistent and shared decision, even in the presence of faults or failures. In a distributed system, nodes may be geographically dispersed, interconnected through a network, and subject to potential communication failures or malfunctions (Geeks for Geeks, 2019). Consensus algorithms help these nodes agree on a particular value or outcome, such as a transaction order, data state, leader election, or any other decision that requires collective agreement.

Blockchain technology has given rise to various consensus algorithms, such as Proof-of-Stake (PoS), Proof-of-Luck (PoL), Proof-of-Burn (PoB), Proof-of-Space (PoSpace), Non-linear Proof-of-Work (nlPoW), and Proof-of-Authority (PoA) (Oracle Corporation, 2020). These algorithms are widely used in the industry and support popular cryptocurrencies like Bitcoin (PoW), Ethereum (PoS), Binance Coin (PoA), Cardano (PoS), and Polygon (PoS plus PoA) (Fireship.IO, 2021).

Consensus algorithms are techniques used to reach agreement among a group of nodes in a distributed system, where they vote on the best decision benefiting everyone. They ensure uniformity and fairness in online systems (Geeks for Geeks, 2019). These algorithms fall into two main categories: proof-based and voting-based. 

Proof-based consensus algorithms, initially proposed for Bitcoin, have several probabilistic variants, meaning there is a chance that more than one honest participant may propose a valid block. Nodes in proof-based algorithms must show that they are qualified to do extra work, often based on their computing power, and they receive rewards for adding blocks to the Blockchain (Averin and Cheskidov (2019)). 

Voting-based consensus algorithms require all participants in the network to be known. These algorithms ensure that the system functions even if some participants malfunction or fail. Consensus algorithms are critical in maintaining integrity and agreement within distributed systems like blockchain networks (Cruikshank, Ahmad, Johar, Durrani, and Asher (2021)).

The following sections will dive deep into proof-based and voting-based consensus algorithms, how they work, and their advantages and disadvantages.

### 2.2.2.1 Proof-Based Consensus Algorithms.
 
This section introduces the concept of proof-based consensus algorithms. The first proof-based algorithm was PoW, proposed by Nakamoto (Kyungbaek and Giiang-Truong (2018)). There are many proof-based algorithms, some of which will be discussed in this subsection. The premise of the proof-based consensus algorithm is that among many participants in the network, the node that performs sufficient proof will get the right to add a new block to the chain and receive the reward (Pahlajani, Kshirsagar and Pachghare (2019)).

Proof-based algorithms have different versions (Pahlajani, Kshirsagar and Pachghare (2019)).
* 	Proof of Work (PoW) – solving a mathematical puzzle (Proof-of-Work (PoW)).
* 	Proof of Stake (PoS) – having more stake in the Blockchain (Proof-of-Stake (PoS)).
* 	Delegated Proof of Stake (DPoS) – Delegation of responsibilities (Delegated Proof-of-Stake (DPoS)). 
* 	Proof of Luck (PoL)– random selection (Proof-of-Luck (PoL)).
* 	Proof of Importance (PoI) – A more extensive size hard disk is required (Proof-of-Importance (PoI)).
* 	Non-Linear Proof-of-Work (nlPoW) – Non-Linear Difficulty (Non-Linear Proof-of-Work (nlPoW))

_**Proof-of-Work (PoW)**_

Proof-of-Work (PoW) is used by most cryptocurrencies currently in circulation (Averin & Cheskidov, 2019). PoW was first published in 1993 by Cynthia Dwork and Moni Naor and later applied by Satoshi Nakamoto in the Bitcoin whitepaper 2008. Cryptocurrencies such as Litecoin and Bitcoin utilize this algorithm (Wang, et al., 2019).

In the world of blockchain technology, one crucial aspect that ensures the integrity and security of the system is the process of block proposers voting on which Block to add to the Blockchain. This fascinating concept is deeply intertwined with the principles of distributed consensus and decentralized decision-making, forming the foundation of most modern cryptocurrencies like Bitcoin (Fireship.IO, 2021).
 
At the heart of this process lies the notion of computational power, which significantly impacts a block proposer's voting influence. Researchers Averin and Cheskidov (2019) and Bezuidenhout, Nel, and Maritz (2023) have shed light on how the computational capabilities of individual block proposers determine their voting power within the network. Essentially, the more computational power a block proposer possesses, the greater their say in determining which Block gets added to the Blockchain.
 
However, how does a block proposer propose a block to be added? This is where the concept of Proof-of-Work (PoW) comes into play, a term first introduced by Mihaljević, Žagar, and Bach (2018). Miners, also known as block proposers, scan for a particular value that produces a hash with a certain number of leading zero bits when subjected to a hash function. This value is what we call the "nonce." The process involves repeatedly modifying the value and adding different nonces until the desired hash is achieved.

Wang et al. (2019) emphasized that when a miner successfully finds the correct nonce that fulfills the PoW requirement, they have satisfied the criteria to add the proposed Block to the Blockchain. It is a moment of triumph and reward for the miner, who has secured the next Block in the chain thanks to their computational prowess and dedication. One might wonder, how challenging is it to find the correct nonce? Mihaljević, Žagar, and Bach (2018) have pointed out that the difficulty of finding the correct nonce increases as time passes and after every 2016 blocks are appended to the Blockchain. This clever mechanism ensures that the average time to add a block remains relatively stable at around 10 minutes, regardless of the ever-increasing computational power in the network. The reward for successfully mining a block is a virtual currency, with Bitcoin being the prime example (Kyungbaek & Giiang-Truong, 2018). This incentive encourages miners to compete in a race to find the correct nonce and be the first to propose a new block, thus enhancing the security and reliability of the Blockchain. The process of finding a nonce is visualised in Figure 2 6.

The security aspect of the PoW mechanism lies in the fact that once a block is added to the Blockchain, it becomes an integral part of the system. Attempting to change or alter any previous block would necessitate redoing the work for that and all subsequent blocks. This is where the tremendous computational resources required for mining play a crucial role. As Kyungbaek and Giiang-Truong (2018) highlighted, the SHA-256 algorithm in the mining process makes guessing the nonce incredibly difficult. Therefore, altering a block's content after it has been mined becomes an arduous and resource-intensive task, effectively deterring any malicious attempts at tampering with the Blockchain. 

![image](https://github.com/RapsLepeli/Proof-of-Work-Implementation/assets/50484534/04baf265-150c-4829-a5fc-dd63aec856bb)

```
Figure 2 6: Process of guessing the nonce (Kyungbaek & Giiang-Truong, 2018)
```

To conclude, block proposers voting on which Block to add to the Blockchain is an intricate dance of computational power, Proof-of-Work, and cryptographic algorithms. This ingenious mechanism maintains the blockchain system's immutability, security, and decentralisation. Miners, equipped with their computational might, play a pivotal role in ensuring the continued growth and reliability of the Blockchain, making it a revolutionary technology with far-reaching implications for various industries in the years to come.

_**Proof-of-Stake (PoS)**_

Proof of Stake (PoS) was introduced in 2012 with the cryptocurrency PeerCoin (Mihaljević, Žagar, & Bach, 2018). As one of the most popular consensus algorithms in blockchain networks, PoS operates as a hybrid system, utilising Proof of Work (PoW) for initial coin minting and primarily relying on PoS for security (Averin & Cheskidov, 2019). In a PoS system, the concept of "coin-days" is essential, where the age of each coin is measured in terms of the time it has remained unspent (Wang et al., 2019). Once the coins are spent in a transaction, their age is reset to zero.
 
The main distinction between PoS and PoW lies in their selection of the main chain. PoS chooses the chain with the highest consumed coin age, while PoW selects the chain with the most computational work (Mihaljević, Žagar, & Bach, 2018). To participate as a validator in the PoS system, one must stake a certain amount of cryptocurrency. The system determines the target amount required for a validator to mint a new block, subject to the condition proofhash < coins * age * target (Wang et al., 2019). The proof hash refers to an obfuscation sum dependent on the stake. At the same time, coins represent the number of coins spent for mining and age signifies the age of these coins. Figure 2 7 depicts how the PoS algorithm works.

![image](https://github.com/RapsLepeli/Proof-of-Work-Implementation/assets/50484534/04c3857f-191c-4bfa-9bf1-08529893bd96)

```
Figure 2 7: Proof of Stake Depiction (Kesonpat, 2018)
```

The introduction of PoS aimed to address the resource-intensive nature of PoW (Averin & Cheskidov, 2019). The algorithm's dependency on a validator's stake means that the higher the stake, the greater the likelihood of being chosen as a validator. PoS boasts inherent security measures since validators are chosen based on asset holdings (Kyungbaek & Giiang-Truong, 2018). This selection process is automatic and does not require any voting. Averin and Cheskidov (2019) argue that for an attacker to conduct a Double Spending attack, they would need to control over 50% of the total currency, which would be a costly and unfeasible undertaking.
 
Despite its advantages, PoS is not without vulnerabilities. Low-cost attacks are possible as it is relatively easy to create invalid blocks, leading to a Nothing-at-Stake problem where multiple forks in the Blockchain may occur, causing delays (Wang et al., 2019). Additionally, coin age accumulation attacks are conceivable, which could impact the fairness of the system for validators with fewer assets (Bezuidenhout, Nel, & Maritz, 2023). Similar to mining pools in PoW, participants in PoS may collude by forming staking pools, potentially undermining the network's security (Wang et al., 2019). Moreover, individual participants might strategically buy assets to increase their chances of proposing new blocks, creating market shocks, and concentrating block proposal power among high asset holders (Mihaljević, Žagar, & Bach, 2018). This concentration of power could lead to increased centralisation, where only large asset holders can effectively participate in block creation (Averin & Cheskidov, 2019). Wang et al. (2019) also describe the "Mathew effect," whereby the total amount of equity under the PoS consensus mechanism becomes multiplied by the number of coins held over time, leading to a winner-take-all situation.
 
In conclusion, PoS represents an intriguing consensus algorithm with potential benefits, including energy efficiency and inherent security measures. However, it is not without its challenges and potential vulnerabilities, particularly concerning the concentration of power and the potential for strategic behavior among participants. As the blockchain space continues to evolve, researchers and developers must address these concerns while refining PoS and other consensus mechanisms to ensure the robustness and decentralization of future blockchain networks.

_**Delegated Proof-of-Stake (DPoS)**_

Delegated Proof of Stake (DPoS) was developed to address the challenges of transaction processing times in Proof of Work (PoW) and Proof of Stake (PoS) systems (Bezuidenhout, Nel, & Maritz, 2023). DPoS achieves this by selecting a small subset of participants, known as witnesses or delegates, to validate new blocks, making the validation process more efficient than involving the entire stakeholder group (Mihaljević, Žagar, & Bach, 2018).
 
In DPoS, the mining right is not based on a proposer's assets; instead, the right to elect delegates who construct and validate new blocks on behalf of all participants is granted (Mihaljević, Žagar, & Bach, 2018). A new validation group, or "board of directors," is chosen for each Block to be added, and block proposers are rewarded for each Block they produce. However, suppose a block proposer fails to produce a block after being elected. In that case, they may be voted out in future elections (Mihaljević, Žagar, & Bach, 2018).

Selecting representatives in DPoS involves owners with the most substantial balances choosing their representatives, who have the right to sign blocks. The representative with one or more percent of all votes goes to the council. The following representative is elected circularly from the formed "board of directors" (Averin & Cheskidov, 2019) (Zhou et al., 2019). Suppose a representative misses their turn in signing a block. In that case, they lose the delegated votes, and the next most suitable candidate is elected. However, owners who delegate their votes can withdraw their votes from their representatives anytime, retaining control over their assets (Averin & Cheskidov, 2019).

DPoS's consensus process consists of two main steps: witness election and the witnesses' Block. Witnesses are responsible for witnessing transactions, verifying signatures, and time stamps but do not participate. Any node can vote to become a witness, with the likelihood of being chosen increasing with the number of assets held. The list of witnesses is rotated every 24 hours, and they are paid for each Block they produce, with their salary levels determined by the votes they receive (Zhou et al., 2019).
 
The advantages of DPoS include addressing the incomplete decentralization found in PoS due to the cumulative influence of small stakeholders, making DPoS more democratic (Wang et al., 2019). DPoS also allows for large transaction volumes with little computational power, making it more scalable than PoW and PoS (Bezuidenhout, Nel, & Maritz, 2023). Additionally, DPoS enables balance holders to delegate their votes and receive additional income from their ownership, reducing costs compared to classic PoS (Averin & Cheskidov, 2019).
 
However, DPoS has some disadvantages. While it improves upon PoS, participants' influence ultimately stems from their stake, potentially leading to centralization (Wang et al., 2019). Moreover, DPoS relies on asset owners to take an active interest in governing the system. Issues like bribery can affect the network's functioning, as seen in the EOS bribery problem (Mihaljević, Žagar, & Bach, 2018).
 
In summary, DPoS addresses transaction processing challenges by selecting a small subset of participants as witnesses to validate new blocks. While it offers advantages like scalability and cost-effectiveness, it also faces potential drawbacks related to centralization and governance issues. Nevertheless, DPoS represents an innovative approach to consensus mechanisms within blockchain networks.

_**Proof-of-Luck (PoL)**_

Proof of Luck (PoL) is a consensus algorithm designed to address the high resource consumption and increase transaction throughput in blockchain networks (Bezuidenhout, Nel, & Maritz, 2023). Each Block in the PoL system is assigned a "Luck" value generated by a Trusted Execution Environment (TEE), which is a random number between zero and one (Cruikshank, Ahmad, Johar, Durrani, & Asher, 2021). The Block with the highest luck value becomes the preferred Block. The luck value is calculated by summing all the luck values within each chain block from the genesis block to the latest Transaction (Kyungbaek & Giiang-Truong, 2018).
 
Before a block is mined, its proof is broadcast to the network. A delay is imposed based on the Block's luck value, with higher luck values receiving shorter delay times (Cruikshank, Ahmad, Johar, Durrani, & Asher, 2021). PoL is an extension of Proof-of-Elapsed-Time (PoET), incorporating a TEE for sequential block creation, where participants are assigned a waiting time and announce blocks when their waiting time expires (Bezuidenhout, Nel, & Maritz, 2023).

While PoL has certain advantages, such as energy efficiency, fast transaction times, and decentralized consensus, its reliance on a TEE requires a trusted third party, making it unsuitable for fully decentralized systems (Bezuidenhout, Nel & Maritz, 2023). PoL's fairness lies in allowing all nodes to agree on the main chain with the highest lucky value. It provides a certain level of security against attacks like double spending, as attackers must rely on luck to succeed (Kyungbaek & Giiang-Truong, 2018).
 
The advantages of PoL include being energy-efficient, fast, decentralized, and secure due to the requirement of a significant stake to become a leader (Cruikshank, Ahmad, Johar, Durrani, & Asher, 2021). However, it is vulnerable to 51% attacks if a single entity controls most computing power and is susceptible to forks, potentially impacting transaction validity. PoL also requires a large number of nodes to ensure security, which might be challenging for smaller networks, and its limited track record raises questions about its effectiveness and security in real-world scenarios (Cruikshank, Ahmad, Johar, Durrani, & Asher, 2021).
 
Overall, PoL presents an innovative approach to achieving consensus in blockchain networks. However, further research and practical implementation are needed to fully evaluate its capabilities and potential drawbacks in various use cases.

_**Proof-of-Importance (PoI)**_

Proof-of-Importance (PoI) is used within the NEM network (Mihaljević, Žagar, & Bach, 2018). The New Economy Movement (NEM) is a non-profit organization that intends to develop a smatter and technologically advanced blockchain system (Averin & Cheskidov, 2019). Also known as the innovative asset blockchain, it is a technology platform that seeks to manage assets and data efficiently at a low cost (Averin & Cheskidov, 2019).

PoI is a fair consensus algorithm that rewards users actively contributing to the network and penalizes those who are not (Kyungbaek & Giiang-Truong, 2018). It is more energy-efficient than consensus algorithms like Proof of Work (PoW). It relies on network participation and user activity to validate transactions (Kyungbaek & Giiang-Truong, 2018). It is highly scalable and requires a significant stake in the network to be considered for block validation, making it difficult for a malicious actor to take control of the network (Kyungbaek & Giiang-Truong, 2018).
 
PoI has disadvantages such as centralization, complexity, vulnerability to attacks, lack of adoption, and lack of real-world application (Kyungbaek & Giiang-Truong, 2018). Centralization can lead to a small group of users controlling the majority of transactions, which could compromise the decentralized nature of the Blockchain (Kyungbaek & Giiang-Truong, 2018). Complexity can limit the number of users who can participate in the network and vulnerability to attacks such as Sybil attacks (Kyungbaek & Giiang-Truong, 2018). PoI is a relatively new consensus algorithm that other blockchain networks have not adopted widely.

_**Non-Linear Proof-of-Work (NlPoW)**_

Non-Linear Proof-of-Work (NlPoW) is a consensus algorithm aimed at reducing the high resource consumption of traditional Proof-of-Work (PoW) while maintaining a secure and efficient blockchain network. NlPoW introduces a novel approach to the mining process, departing from the linear and computationally intensive nature of PoW.
 
In NlPoW, each Block is assigned a "Non-Linear Difficulty" value instead of a fixed numerical target, as seen in PoW. This Non-Linear Difficulty is dynamic and varies based on the number of miners and their computational power in the network (Bezuidenhout, Nel, & Maritz, 2023). The difficulty increases as more miners join the network and vice versa. This mechanism ensures that block mining remains challenging and adjusts to the network's changing computational capacity, allowing for better scalability.
 
The mining process in NlPoW is less competitive and more collaborative than PoW. Instead of miners competing against each other to find the right solution, they work together to solve complex mathematical puzzles that rely on the network's entire computational capacity (Bezuidenhout, Nel, & Maritz, 2023). This approach promotes a cooperative environment and reduces the need for excessive computational power, making NlPoW more energy efficient. 
The advantages of NlPoW include its energy efficiency, scalability, and adaptability to varying network conditions. By dynamically adjusting the difficulty based on the number of miners, NlPoW can maintain a stable block generation time and handle fluctuating transaction volumes effectively. 
However, as NlPoW is a relatively new consensus algorithm, it may require further research and practical implementation to assess its long-term effectiveness and security. Nevertheless, it presents an innovative and promising alternative to traditional PoW, providing a more sustainable and collaborative approach to achieving consensus in blockchain networks.

### 2.2.2.2 Summary of proof-based consensus algorithms

PoW is a consensus algorithm used in Bitcoin and other cryptocurrencies, which requires miners to solve complex mathematical problems to validate transactions and add blocks to the Blockchain. PoS is an alternative to PoW that requires users to hold a certain amount of cryptocurrency and is more energy-efficient and cost-effective than PoW. PoL is a relatively new consensus algorithm that relies on the random selection of a leader node in the network to create a block containing transactions validated by other nodes in the network. PoI is used in the NEM blockchain and considers a user's overall contribution to the network, including their transaction history and network activity. DPoS is a variation of PoS used in some blockchain networks, such as EOS and TRON, which allows token holders to vote for delegates who will perform the validation on their behalf. PoI is designed to be fair and scalable but may be vulnerable to centralization.

### 2.2.2.3 Vote-based consensus algorithms.
 
For a vote-based algorithm to work, the nodes responsible for verifying the transactions should be known and adjustable to make communication easier (Kyungbaek & Giiang-Truong, 2018). The main difference between proof-based and vote-based algorithms is that in proof-based consensus, nodes are free to join and withdraw from the network, while in vote-based consensus, for a round, nodes chosen to verify cannot leave until the round is over (Gramoli, 2020). Other than verifying the ledger, in voting-based consensus, all nodes need to verify the Transaction together (Kyungbaek & Giiang-Truong, 2018). Voting consensus algorithms are preferable in a private blockchain, where the nodes are known (Pahlajani, Kshirsagar, & Pachghare, 2019).
Voting-based consensus is similar to traditional methods for tolerating faults used in distributed systems (Kyungbaek & Giiang-Truong, 2018). This consensus is designed to resist the following worst-case scenarios:
* 	If some nodes in the network have crashed.
* 	If nodes are destabilised.

If some nodes do crash, the remaining nodes will wait for messages from the remaining nodes. However, if some nodes do not run, the normal nodes do not receive enough evidence to decide.

When each node executes work, some nodes might be subverted, resulting in different messages between the nodes. Thus, the ledger is different for other nodes, and the system fails (Gramoli, 2020). If nodes have crashed, messages cannot be sent as communication for crashed nodes is stopped, making it difficult to make the final decision (Gramoli, 2020).

Looking at the given worst-case scenarios, voting-based algorithms are classified into two categories (Kyungbaek & Giiang-Truong, 2018):
* 	Byzantine fault tolerance consensus : Mitigates the issues with crashed and subverted nodes.
* 	Crash fault tolerance consensus: Mitigates issues uncounted with only crashed nodes.

Algorithms that fall under these two categories assume that Among N nodes, there should be at least t nodes (t<N) operating normally. However, Crash fault tolerance consensus algorithms also set t=N/2+1, while Byzantine fault tolerance consensus algorithms set t=2N/3+1 (Kyungbaek & Giiang-Truong, 2018), (Gramoli, 2020). 
 
These algorithms solve the scalability problem and provide low commissions, but delegation introduces an element of centralisation (Averin & Cheskidov, 2019). 
The vote-based algorithms discussed in this section include.
* 	Delegated Byzantine Fault Tolerance (DBFT) 
* 	Practical Byzantine Fault Tolerance (PBFT)
 
_**Delegated Byzantine Fault Tolerance (DBFT)**_

This algorithm is a variant of the standard Byzantine Fault Tolerance  algorithm (Mihaljević, Žagar, & Bach, 2018) . It is described in the NEO whitepaper that it splits clients within a P2P network into two different types: bookkeepers and ordinary nodes. Ordinary nodes do not participate in determining consensus but vote on which bookkeeper node they wish to support. The successfully elected bookkeepers are then included in the consensus process (Gramoli, 2020).

In this process, a random bookkeeper node broadcasts its transaction data to the rest of the network (Gramoli, 2020). If at least 66% of the elected bookkeepers agree that the data is valid, it is committed permanently to the Blockchain (Mihaljević, Žagar, & Bach, 2018).

The DBFT algorithm works in the following steps (Mihaljević, Žagar, & Bach, 2018):
* 	Propose: A node offers a new block containing a series of transactions in this stage.
* 	Verification: The consensus nodes validate the proposed Block and ensure it follows the Blockchain's standards, such as the maximum block size and transaction validity. Once the Block has been validated, the consensus nodes broadcast it to the network.
* 	Preparation: The consensus nodes begin to prepare for block confirmation in this step. They start by announcing their intention to confirm the Block.
* 	Commitment: A block is considered committed and added to the Blockchain when two-thirds of the consensus nodes broadcast their desire to confirm it.
Figure 2 8 depicts how a basic DBFT algorithm functions.

![image](https://github.com/RapsLepeli/Proof-of-Work-Implementation/assets/50484534/b8b6a9bc-e622-45cc-bea7-25fb8673fde3)

``` 
Figure 2 8: DBFT algorithm (vice, 2018)
```
DBFT is a promising consensus algorithm that could offer a more efficient and scalable alternative to traditional Byzantine Fault Tolerance (BFT) (Mihaljević, Žagar, & Bach, 2018). It reduces communication overhead and the speed of block confirmation and allows for faster finality. However, it relies on a small set of consensus nodes, which could make the network vulnerable to attacks (Mihaljević, Žagar, & Bach, 2018). DBFT networks typically use incentives and penalties to mitigate this risk to encourage consensus nodes to act in the network's best interest.

DBFT is a consensus algorithm that uses a small set of consensus nodes to achieve consensus among nodes in a distributed network (Mihaljević, Žagar, & Bach, 2018). It is designed to be more efficient and scalable than traditional BFT algorithms. However, it can be vulnerable to centralization if the consensus nodes are not appropriately rotated (Mihaljević, Žagar, & Bach, 2018). To address this issue, some DBFT networks use a system of rotating consensus nodes. New nodes are elected periodically to take on the role of consensus nodes. Additionally, DBFT is designed to handle Byzantine faults, which are caused by malicious nodes in the network. This ensures that the network can continue functioning even if a few nodes are malicious (Mihaljević, Žagar, & Bach, 2018).

_**Practical Byzantine Fault Tolerance (PBFT)**_

Practical Byzantine Fault Tolerance is a consensus algorithm Barbara Liskov and Miguel Castro developed in the late 1990s. PBFT was designed to work efficiently in asynchronous (no upper bound on when the response to the request will be received) systems. It is optimized for low overhead time. Its goal was to solve many problems associated with already available Byzantine Fault Tolerance solutions. Distributed computing and Blockchain are two examples of application areas (Geeks for Geeks, 2019).

Some of PBFT's advantages include the following:
* 	Energy efficiency: PBFT can achieve distributed consensus without carrying out complex mathematical computations (like in PoW). Zilliqa uses PBFT with PoW-like complex computations every 100th Block.
* 	Transaction finality (Geeks for Geeks, 2019): When finalized and agreed upon, transactions do not require multiple confirmations (as in the case of Bitcoin's PoW mechanism, where each node individually verifies all transactions before adding the new Block to the Blockchain, confirmations can take between 10-60 minutes depending on how many entities confirm the new Block) (Wang, et al., 2019).
* 	Low reward variance: Every node in the network responds to the client's request so that every node can be incentivized. This results in a low variance in paying the nodes who assist in decision-making. (Geeks for Geeks, 2019)
* 	Stable Network (Wang, et al., 2019)

Furthermore, some of PBFT disadvantages include (Wang, et al., 2019):
* 	Low scope of application: only for alliance chain and private chain.
* 	The system node is fixed: it cannot cope with the open environment of the public chain and only applies to the alliance chain.
* 	Low fault tolerance: The PBFT algorithm requires the total number of nodes n≥3f+1 (where f represents the number of malicious nodes). The system's failed nodes shall not exceed 1/3 of the nodes of the whole network, and the fault tolerance rate is relatively low.

FT is a highly fault-tolerant consensus algorithm requiring two-thirds of nodes to agree on a transaction or Block before it can be committed (Wang, et al., 2019). It requires a high degree of coordination among nodes in the network, which can lead to increased latency and reduced performance. It is not as scalable as other consensus algorithms. It may not be suitable for large blockchain networks with a high volume of transactions (Wang, et al., 2019).

### 2.2.2.4 Summary vote-based consensus algorithms. 

DBFT is a voting-based consensus algorithm that relies on a small set of consensus nodes to achieve consensus among nodes in the network (Averin & Cheskidov, 2019). The consensus nodes use a voting system to achieve consensus, with a two-thirds majority required to confirm a transaction or Block (Gramoli, 2020). DBFT is designed to be more efficient and scalable than traditional Byzantine Fault Tolerance (BFT) algorithms and can handle Byzantine faults. It has a potential disadvantage of centralisation if a few nodes control most of the consensus. However, some DBFT networks use a system of rotating consensus nodes to reduce the risk of centralisation. PBFT is designed to be fault-tolerant and requires a two-thirds majority of nodes to agree on a transaction or Block before it can be committed (Gramoli, 2020). DBFT requires a high degree of coordination among nodes in the network, which can lead to increased latency and reduced performance. Both algorithms have advantages and disadvantages and may not be suitable for all blockchain networks.

### 2.2.2.5 Hybrid and Variant consensus algorithms. 

This section focuses on Hybrid and Variant algorithms. Hybrid and variant consensus algorithms offer diverse approaches to achieving agreement and validation in blockchain networks. Here is a summary of some notable algorithms:
	* Proof of Authority (PoA): Relies on a fixed set of trusted validators based on their identity and reputation to create blocks and validate transactions.
* 	Proof of Elapsed Time (PoET): Uses a trusted execution environment (TEE) to select a validator to create a block randomly.
* 	Proof of Burn (PoB): Requires users to burn or destroy a certain amount of cryptocurrency to be eligible to create a block.
* 	Proof of Capacity (PoC): Validators prove their commitment to the network by demonstrating allocated storage capacity.
* 	Proof of Authority + Proof of Stake (PoA+PoS): A hybrid algorithm combining PoA and PoS, allowing validators to participate based on identity and stake.
* 	Proof of Stake + Master nodes (PoS+MN): Combines PoS with master nodes that provide additional network services.
* 	Proof of Work + Proof of Stake (PoW+PoS): A hybrid algorithm combining PoW and PoS, where users participate based on computational power and stake.
* 	Federated Byzantine Agreement (FBA): Involves a federation of nodes reaching an agreement through iterative voting rounds.
* 	Proof of Weight (PoWeight): Assigns weights to nodes based on their contribution, with higher-weight nodes having better chances to create blocks.
* 	Proof of Activity (PoA): A hybrid algorithm combining PoW and PoS, requiring miners to solve a cryptographic puzzle before block creation.
* 	Proof of Identity (PoI): Requires user identity verification before participating in the network.
* 	Proof of Reputation (PoR): Considers a user's reputation and behaviour within the network for consensus.
* 	Proof of History (PoH): Utilises verifiable delay functions to create a network history and ensure consensus.
* 	Proof of Burn + Proof of Work (PoB+PoW): A hybrid algorithm combining PoB and PoW, where users burn cryptocurrency before participating in mining.
* 	Proof of Authority + Proof of Weight (PoA+PoWeight): A hybrid algorithm combining PoA and PoWeight, with validators chosen based on authority and contribution.

Other algorithms mentioned include Dfinity, Crash-Resistant Fault Tolerance, HyRand, RandHerd, and Verifiable Random Functions (VRFs). As the blockchain ecosystem evolves, more innovative consensus algorithms will likely emerge to address scalability, energy efficiency, governance, privacy, and interoperability challenges.

### 2.2.2.6 The current landscape of consensus algorithms 

The most used consensus algorithms in the blockchain landscape today are Proof of Work (PoW), Proof of Stake (PoS), and Delegated Proof of Stake (DPoS) (Averin & Cheskidov, 2019). Popular blockchain networks have widely adopted these algorithms for various reasons, such as security, scalability, and decentralization (Bezuidenhout, Nel, & Maritz, 2023). PoW is the consensus algorithm used by the Bitcoin network. It is also used by several other blockchain networks (Geeks for Geeks, 2019). It is highly secure and provides a high level of resistance to attacks, making it an attractive choice for networks with a high value of assets (Gramoli, 2020). PoS is more energy efficient than PoW, which does not require miners to solve complex cryptographic puzzles. Participants in a PoS network can earn rewards by holding a certain amount of the network's native cryptocurrency (Kesonpat, 2018). DPoS is designed to be highly scalable and decentralized, with many delegates responsible for validating transactions and blocks in the Blockchain (Kyungbaek & Giiang-Truong, 2018). PoW, PoS, and DPoS are famous for their respective advantages and will likely continue to be famous for future blockchain developments (Nesbit, 2023).

Various aspects are considered while selecting a consensus method for a blockchain network. Among the most crucial factors are (Wang, et al., 2019), (Zhou, et al., 2019):
* 	Security: The consensus algorithm must provide a high level of security to avoid attacks and ensure network integrity.
* 	Scalability: The consensus algorithm must handle many transactions while scaling as the network grows.
* 	Decentralization: Instead of being controlled by a small group of individuals or entities, the consensus method should ensure that power and decision-making are distributed across many network participants.
Energy efficiency: The consensus method should be designed to use as little energy as possible to validate network transactions and blocks.

### 2.2.2.7 The Future of Consensus Algorithms
 
In the future, several trends will likely emerge in the consensus algorithms field. These include an increased focus on energy efficiency, greater emphasis on scalability, increased experimentation with hybrid consensus models, and greater emphasis on governance mechanisms to ensure transparency and accountability in decision-making around consensus algorithms and other essential network issues (Daly, 2023). These trends will likely lead to greater adoption of Proof of Stake and other algorithms that do not require the high levels of energy consumption associated with Proof of Work. 
The adoption of consensus algorithms in specific use cases is becoming increasingly important as the number of blockchains grows. This requires consensus algorithms that can communicate with each other and reach agreements across different networks, as well as standardization of consensus protocols to enable the seamless exchange of information across networks. Consensus algorithms that offer better privacy and confidentiality protections are fundamental in sensitive data such as healthcare, voting, and identity management (Daly, 2023).

## 2.3 Conclusion

Blockchain technology is endorsed for its decentralized infrastructure and peer-to-peer nature, with its essential characteristics of decentralization, persistency, anonymity, and security. This literature review overviews blockchain architecture and critical characteristics, including proof-based and vote-based consensus algorithms. It compares these two types based on their characteristics, highlighting the advantages and drawbacks of each category.
This literature review focuses on proof-based algorithms, such as Proof of Work (PoW), Proof of Stake (PoS), Delegated Proof of Stake (DPoS), Proof of Luck (PoL), Proof of Importance (PoI), and Non-Linear Proof of Work (NlPoW).

Each algorithm has its strengths and weaknesses, and its suitability depends on the specific requirements and goals of the blockchain network. PoS and its variations, including DPoS, offer energy efficiency and cost-effectiveness. At the same time, PoW remains widely used but faces criticism for its high energy consumption. PBFT and DBFT provide fault tolerance but may have limitations in terms of scalability and decentralization. As the blockchain space continues to evolve, consensus algorithms will continue to be a subject of research and development to address various challenges and optimize network performance.

## 2.4 Summary
This section focuses on a literature review incorporating a comparative discussion of the existing systems and available technology, defining the terminology for the project, giving sufficient background for the project, and giving a solid foundation for the system built in the project. Chapter 3: requirements and analysis workflow will discuss the system’s use cases and scenarios.
