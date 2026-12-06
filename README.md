## What Is a Private EVM Blockchain, and Who Offers One ?



## What Is a Private EVM Blockchain?

![Research comparison infographic](./WhatsApp%20Image%202026-12-06%20at%209.48.04%20AM.jpeg)

A private EVM blockchain is a permissioned blockchain that uses the Ethereum Virtual Machine (EVM) to execute smart contracts while restricting who can participate in the network and access its data.

It allows institutions to use familiar tools such as Solidity and Ethereum development frameworks while controlling network access, governance and transaction visibility.

Examples include Besu, ZKsync Prividium and Rayls Sovereign. However, they use different approaches to privacy, network operation and data management.

# Sources :
https://docs.besu-eth.org/private-networks

https://docs.zksync.io/zk-stack/prividium/overview

https://docs.rayls.com/docs/a-warm-introduction-rayls-sovereign

## Private EVM vs Public EVM Blockchain
Both private and public EVM blockchains execute smart contracts using the Ethereum Virtual Machine. Their main differences are access, governance and data visibility.

![Private EVM infrastructure comparison](./WhatsApp%20Image%202026-12-06%20at%209.48.05%20AM.jpeg)

One important point: permissioning does not automatically make transaction data confidential. A private network still needs an appropriate privacy design to determine what participants, operators and authorised auditors can see.

# Sources :
https://docs.besu-eth.org/private-networks/concepts/permissioning

https://docs.zksync.io/zk-stack/prividium/architecture

https://docs.rayls.com/docs/rayls-private-networks

## Who Offers Private EVM Blockchain Infrastructure?
Several projects provide infrastructure that institutions can use to build or operate permissioned EVM environments. They do not all provide the same privacy model.

# Besu (formerly Hyperledger Besu)

Besu is an open-source Ethereum client that supports both public Ethereum networks and private, permissioned EVM networks.

Institutions can deploy Besu nodes and configure permissioning and consensus mechanisms such as QBFT and IBFT 2.0.

However, restricting network participation does not automatically hide transaction information. Besu’s maintainers announced that its former Tessera-based privacy functionality would be deprecated and removed from the main codebase. Institutions that require confidential transactions should therefore consider additional privacy solutions and verify the features supported by their chosen Besu version.

# What institutions should consider : 
validator governance, node access, data visibility, privacy integration and infrastructure maintenance.

# Official references :
https://besu-eth.org/

https://docs.besu-eth.org/private-networks

https://docs.besu-eth.org/private-networks/concepts/permissioning

https://www.lfdecentralizedtrust.org/blog/sunsetting-tessera-and-simplifying-hyperledger-besu

# ZKsync Prividium
ZKsync Prividium provides institutions with a private, permissioned blockchain built on the ZKsync Stack.

It operates as a Validium chain. Transaction data and state are stored off-chain, while state updates and zero-knowledge validity proofs are submitted to Ethereum.

An institution operates its Prividium environment and uses its permissioning system to control who can access the network and what they can do.

This architecture keeps transaction data off the public chain while using Ethereum to verify state updates. However, institutions still need to evaluate the data-availability arrangements and the infrastructure operators they trust.

# What institutions should consider :
data availability, operator trust, permissioning, auditor access, Ethereum settlement assumptions and infrastructure requirements.

# Official references:
https://docs.zksync.io/zk-stack/prividium/overview

https://docs.zksync.io/zk-stack/prividium/architecture

https://docs.zksync.io/zk-stack/prividium/permissions-overview

# Rayls Sovereign
Rayls Sovereign provides an institution-operated, EVM-compatible blockchain that runs within the institution’s own environment or private cloud.

Each institution operates its own ledger, where it can manage tokenised assets, client balances and smart contracts.

When institutions need to transact with one another, their Sovereign chains can connect through a Rayls Private Network. A separate Hyperledger Besu-based Private Network Hub coordinates communication and approved cross-institution activity.

This allows institutions to maintain their own internal environments while participating in a shared network.

However, the Hub and its operator are important parts of the privacy model. Rayls documentation describes governance services that can inspect cross-institution Enygma activity. This is different from transactions that remain entirely within an institution’s own Sovereign ledger.

# What institutions should consider : 
deployment, key management, data governance, auditor access, network governance, the Hub operator’s visibility and cross-institution settlement.

# Official references :
https://docs.rayls.com/docs/rayls-private-networks

https://docs.rayls.com/docs/private-network-architecture

https://docs.rayls.com/docs/private-network-roles

this comparison table defines their functionality

![Rayls independent testing comparison](./WhatsApp%20Image%202026-12-06%20at%209.48.05%20AM%20(1).jpeg)

## How a Private EVM Blockchain Works
To understand how a private EVM environment behaves, I conducted an independent transaction experiment using the Rayls Sovereign local environment.

The aim was to execute a real transaction through one participant and compare what another participant could retrieve.

I used the Rayls CLI to initialise a local environment with two members:

`rayls init — full — members 2 — no-blockscout — public-chain local`

The environment ran in GitHub Codespaces using Docker. It included two participant chains, a Private Network Hub, a local public chain, contracts and supporting services.

Each participant had a separate RPC endpoint:

- Participant A: `http://127.0.0.1:8545`
- Participant B: `http://127.0.0.1:8546`

The endpoints returned different chain IDs: `12345` for A and `12346` for B.

I then submitted a real transaction from the contracts container to Participant A using Foundry Cast. The first attempt with a zero gas price was rejected because it was below the block base fee. I resubmitted using a gas price of 1 gwei, and the transaction succeeded.

The transaction was sent to the conventional dead address with a native value of 1 wei. Separately, the receipt and historical balance queries showed a one-base-unit USDr token movement.

The receipt confirmed successful execution in block 6258 and recorded 21,000 gas used.

I then queried both participant RPC endpoints using the same transaction hash.

The result was different:

Participant A returned the transaction and its successful receipt. Participant B returned `null` for both transaction and receipt lookups.
At block height 6258, the two participants returned different block hashes.
Participant A’s block contained the transaction, while Participant B’s corresponding block had an empty transaction list.

Historical balance queries on Participant A also showed the sender’s USDr balance decreasing by one base unit and the recipient’s balance increasing by one base unit. With 18 decimals, that equals `0.000000000000000001 USDr`.

This demonstrates that, in the tested local environment, the two participant RPC endpoints exposed different transaction histories.

It is important to understand the limit of this result. This was a local demonstration environment using development credentials. It does not prove that every Rayls deployment behaves identically, or that privileged operators and infrastructure administrators cannot access transaction information.

The experiment demonstrates observed participant-specific visibility through the tested RPC interfaces, not complete confidentiality against every possible observer.

# Sources and experiment records:
Rayls Sovereign CLI: https://github.com/raylsnetwork/rayls-sovereign-cli

Rayls local installation documentation: https://docs.rayls.com/docs/installing-a-private-network

Transaction 02 report: https://github.com/Abasiekemeobot120/rayls-private-evm-independent-testing/blob/main/transactions/transaction-02.md

Main research repository: https://github.com/Abasiekemeobot120/rayls-private-evm-independent-testing

## Factors Financial Institutions Should Consider When Choosing a Private EVM Blockchain
Choosing a private EVM blockchain requires more than checking whether it supports Solidity or permissioned access.

# Transaction privacy and data visibility

Institutions should establish who can see transaction amounts, counterparties, balances and smart contract activity. Permissioning alone is not enough.

# Network ownership and governance

They should understand who operates the nodes, approves participants, controls upgrades and manages network decisions.

# Compliance and auditor access

The system should provide appropriate access for authorised auditors and regulators without giving every participant unrestricted access to sensitive financial information.

# Settlement and interoperability

Institutions should assess how the network connects to other institutions, payment systems, public blockchains and external liquidity.

# Data control and infrastructure security

Data residency, key management, access policies, backup arrangements and disaster recovery are important.

# Cost and integration complexity

Licensing, infrastructure, maintenance, security operations and integration with existing banking systems should all be considered.

Our Sovereign experiment also highlights why institutions should test these assumptions directly. A difference in RPC visibility is useful evidence, but it should not replace a full review of operator access, governance and infrastructure controls.

# Further technical references:
https://docs.besu-eth.org/private-networks/concepts/permissioning

https://docs.zksync.io/zk-stack/prividium/architecture

https://docs.rayls.com/docs/private-network-roles

https://docs.rayls.com/docs/private-network-architecture

## Practical Steps an Institution Should Follow Before Choosing

Before selecting a private EVM platform, an institution should:

# 1. Define its privacy requirements: 
Decide which information must remain confidential and who needs access.
# 2. Evaluate ownership and governance:
Identify who operates the network, manages keys and approves participants.
# 3. Test transaction visibility:
Submit transactions in a realistic environment and compare what different participants can retrieve.
# 4. Review integration requirements:
Examine how the platform connects to existing banking, payment and compliance systems.
# 5. Identify limitations: 
Test failure conditions and understand what administrators, validators and other privileged roles can access.
# 6. Compare alternatives: 
Evaluate the privacy model, operational responsibilities, settlement design and cost of each platform.

A technical demonstration is a useful starting point, but production selection requires broader security, governance and operational assessments.

# Further references:
https://docs.besu-eth.org/private-networks

https://docs.zksync.io/zk-stack/prividium/overview

https://docs.rayls.com/docs/a-warm-introduction-rayls-sovereign

https://docs.rayls.com/docs/running-a-private-network

## Where Rayls Fits
Rayls approaches institutional blockchain infrastructure through separate but connected environments.

Rayls Sovereign is the private EVM environment. Each institution operates its own chain within its institutional perimeter.

Rayls Private Networks connect participating Sovereign chains through a permissioned network centred on a Hyperledger Besu-based Private Network Hub.

Rayls also provides Enygma Public, which is different from Sovereign. It is a privacy protocol that operates through smart contracts on the Rayls Public Chain.

Enygma Public allows users to make shielded payments without exposing the payment details in the same way as an ordinary public token transfer. A designated auditor can inspect the payments.

Its privacy model can be summarised as:

# Shielded from the public, not from the auditor

The two Rayls environments should not be confused. Sovereign provides an institution-operated private EVM environment. Enygma Public provides shielded payments on a public blockchain.

For Rayls Private Networks, the network operator also has a defined oversight role. Rayls documentation explains that the operator can inspect cross-institution Enygma transfers, while activity that remains within an institution’s own Sovereign ledger does not pass through the Hub.

# Official references:
https://docs.rayls.com/docs/a-warm-introduction-rayls-sovereign

https://docs.rayls.com/docs/rayls-private-networks

https://docs.rayls.com/docs/enygma-public

https://docs.rayls.com/docs/enygma-privacy-and-auditing

## Privacy Behaviour Observed on Enygma Public
I conducted an independent shielded transfer experiment on the Rayls Enygma Public testnet.

I signed in using a passkey authenticator through my mobile fingerprint, received testnet funds and initiated a reported transfer of 20 RLS to Jerome. Before the operation, the application displayed a shielded balance of 4,900.05 RLS. I observed the end-to-end operation completing in less than 13 seconds.

These interface details are recorded as my observations. The intended 20 RLS recipient payment was not independently reconstructed from the public transaction data.

The transaction was submitted by a relayer, not directly by the user’s wallet address.

The independently checked transaction details were:

# Transaction hash:
0x97e7f9961ae305982547e13efae72ce68a30e3a6ce140916ed404c5f8895c2aa
# - Network: 
Rayls Enygma Public Testnet
# - Chain ID:
7295799
# - Block:
26,916,310
# - Receipt status: 
successful
# - Gas used:
1,513,984
# - Effective gas price:
48 Gwei

![Additional private EVM research illustration](./WhatsApp%20Image%202026-12-06%20at%209.48.04%20AM%20(1).jpeg)

# The public transaction record exposed several details:

- The relayer address and the EnygmaRelay contract were visible.
- The transaction calldata contained a nested call to `Erc20CoinVault.transferV2`.
- The calldata included proof data and encrypted note payloads.
- Three `ciphertextI` entries of 1,088 bytes and three `ciphertextII` entries of 108 bytes were observed.
- A public ERC-20 `Transfer` log recorded 11.52 RLS.
- A `FeeSettled` event recorded an overall amount of 88.32 RLS, with 11.52 RLS labelled as `treasuryPart`.

This shows that a shielded transaction does not mean every part of its blockchain activity disappears. Relayer activity, gas information, contract calls, proof-related data and some token movements can remain publicly observable.

The encrypted note contents were not reconstructed from the public data. The recipient’s decrypted note and the exact receipt of the intended 20 RLS were not independently verified.

# There were also two unresolved technical questions:

- The three 108-byte ciphertext entries did not match the 92-byte output calculated from the inspected pinned source’s AES-GCM helper. The difference was not explained.
- The 11.52 RLS transfer recipient was not independently established as the configured treasury. Its matching amount with the event’s `treasuryPart` does not prove that both records represent the same payment.

The experiment therefore provides evidence of successful transaction execution and observable privacy-related transaction structures. It does not establish complete cryptographic correctness or a fully reconstructed recipient payment.

# Sources and evidence:
Transaction explorer: https://testnet-explorer.rayls.com/tx/0x97e7f9961ae305982547e13efae72ce68a30e3a6ce140916ed404c5f8895c2aa

Transaction 01 technical report: https://github.com/Abasiekemeobot120/rayls-private-evm-independent-testing/blob/main/transactions/transaction-01.md

Enygma Public documentation: https://docs.rayls.com/docs/enygma-public

How Enygma Public works: https://docs.rayls.com/docs/how-enygma-public-works

Who sees what in Enygma Public: https://docs.rayls.com/docs/enygma-public-who-sees-what

Rayls Enygma source repository: https://github.com/raylsnetwork/Enygma

## Institutional Use and Testing of Rayls
Rayls has been involved in several institutional blockchain initiatives in Brazil. These examples show how financial institutions are exploring tokenisation, private networks and digital settlement.

# Núclea : Production tokenisation of receivables

Núclea, a Brazilian financial market infrastructure provider, partnered with Rayls to develop blockchain infrastructure for tokenised financial assets.

Its tokenisation network went into production in June 2024.

As of December 2025 , Rayls Núclea’s Head of Digital Assets reported that the platform had tokenised close to R$1 billion in receivables. He also discussed integration with existing financial systems through a middleware layer called the “translate orchestrator” and reported that the network had reached a peak of approximately 12,000 transactions per second.

This is a reported production use case, not an independent performance audit. The figures and experience were published by Rayls based on its discussion with Núclea.

# Official sources:
https://www.rayls.com/case-studies/nuclea

https://www.rayls.com/blog/nuclea-rayls-ama-recap

# Banco Central do Brasil : Drex pilot

Rayls participated in Brazil’s Drex central bank digital currency pilot.

The Central Bank of Brazil described the first phase as an effort to test privacy and programmability through delivery-versus-payment (DvP) of federal government bonds between customers of different institutions. Interoperability was also one of the objectives.

The Central Bank’s official page states that 16 proposals were selected for the first phase. Rayls separately reports that 16 banks worked with the Central Bank and the Rayls team, including Banco do Brasil, Bradesco, Itaú, Nubank, Santander and XP.

Rayls also reported that feedback from the first phase informed further security work in the second phase, including Enygma.

The Drex work was a pilot, not evidence that all participating institutions deployed Rayls Sovereign in production.

# Official sources:
https://www.bcb.gov.br/estabilidadefinanceira/piloto-drex

https://www.rayls.com/case-studies/banco-central-do-brasil

# XP : USDXP stablecoin

XP, one of Brazil’s major investment platforms, issues the USDXP stablecoin on Rayls, according to Rayls’ published institutional information.

This is an example of an established financial services company using Rayls infrastructure for a digital asset product. However, the public information cited here does not provide a detailed technical account of XP’s deployment architecture or an independent performance assessment.

# Official source:
https://www.rayls.com/products/sovereign

https://www.rayls.com/what-is-rayls

These examples provide different types of institutional evidence: Núclea’s reported production use, the Drex pilot involving multiple financial institutions, and XP’s USDXP issuance. They should not be treated as identical deployments or as independent proof of every privacy and security property of Rayls.

## Observed Experience from Independent Testing
Two experiments were conducted to examine different parts of Rayls infrastructure.

![Additional research infographic](./WhatsApp%20Image%202026-12-06%20at%209.48.05%20AM%20(2).jpeg)

The experiments support two different discussions:

# Transaction 01 Enygma Public:
This experiment helps explain what can be observed around a shielded payment on a public EVM chain. The transaction succeeded, but relayer activity, fee information and encrypted payload structures remained publicly observable. The intended recipient note was not independently reconstructed.

# Transaction 02 Rayls Sovereign:
This experiment helps explain participant-specific transaction visibility in a local private EVM environment. Participant A returned the transaction and receipt, while Participant B did not return them through the queried RPC methods. The participants also had different block hashes at the same height.

They are separate experiments on different Rayls environments. Neither should be treated as proof of every privacy property offered by the wider platform.

The full transaction records, commands, observations and limitations are available in the public repository:

https://github.com/Abasiekemeobot120/rayls-private-evm-independent-testing

# Individual experiment records
Transaction 01 Enygma Public: https://github.com/Abasiekemeobot120/rayls-private-evm-independent-testing/blob/main/transactions/transaction-01.md

Transaction 02 Rayls Sovereign: https://github.com/Abasiekemeobot120/rayls-private-evm-independent-testing/blob/main/transactions/transaction-02.md

## Limitations
These experiments were independent technical tests, not production security audits.

Transaction 01 was conducted on the Enygma Public testnet. Although the transaction receipt, relayer submission, event data and calldata structure were inspected, the recipient’s decrypted note and complete payment lifecycle were not independently reconstructed.

Transaction 02 was conducted in a local Rayls Sovereign demonstration environment. It used development credentials and tested one transaction through two participant RPC endpoints. It did not test every participant role, privileged operator access, production deployment or cross-institution settlement through the Hub.

The results should therefore be read as observations from two specific experiments, not as proof of complete confidentiality, production security or identical behaviour across all deployments.

# Supporting records:
https://docs.rayls.com/docs/private-network-roles

https://docs.rayls.com/docs/enygma-public-who-sees-what

## Conclusion
A private EVM blockchain is not simply a public blockchain with restricted access. Its real value depends on how it manages transaction visibility, institutional control, privacy and settlement.

The two experiments helped demonstrate why these differences matter. On Enygma Public, I observed that a shielded transaction could still expose relayer activity, gas information, fee events and encrypted transaction structures on a public chain. In the local Sovereign experiment, the same transaction was returned by Participant A’s RPC but not by Participant B’s queried RPC methods.

These observations point to practical questions institutions should test before choosing a platform: Who can retrieve transaction data? What can network participants see? What can privileged operators access? How are auditors given access? And how does the network handle transactions between institutions?

The technology description is only the starting point. Institutions should verify these behaviours in a realistic environment and understand the remaining limitations before making a deployment decision.

# Further reading:
https://docs.besu-eth.org/private-networks

https://docs.zksync.io/zk-stack/prividium/architecture

https://docs.rayls.com/docs/a-warm-introduction-rayls-sovereign

https://docs.rayls.com/docs/private-network-roles

https://github.com/Abasiekemeobot120/rayls-private-evm-independent-testing

## Frequently Asked Questions
# Is every private EVM blockchain confidential by default?

No. Permissioning controls who can participate, but additional privacy mechanisms may be needed to hide transaction details.

# Can a private EVM blockchain use Solidity?

Yes. EVM-compatible networks support Solidity smart contracts and familiar Ethereum development tools.

# What is the difference between Rayls Sovereign and Enygma Public?

Rayls Sovereign is an institution-operated private EVM environment. Enygma Public is a privacy protocol that enables shielded payments on the Rayls Public Chain.

# Does the Sovereign experiment prove that Participant B could never access Participant A’s transaction?

No. It showed that the queried Participant B RPC methods did not return the transaction or receipt during the test. It does not prove that privileged operators, administrators or other infrastructure services could not access the transaction.
