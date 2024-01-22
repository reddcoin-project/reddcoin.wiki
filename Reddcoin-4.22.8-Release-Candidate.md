# Reddcoin 4.22.8 Release Candidate Guide

This document outlines some of the features available in the Reddcoin Core 4.22.8 release.

## History

Reddcoin 4.22.8 is a rebase of Reddcoin code onto a fork of Bitcoin v22.0 Core.  
The various components that make up Reddcoin have been incorporated into code to improve the over all user experience and improve the security of user funds.

## Features

With the release of 4.22.8, a number of new features have been included into the core code.

### GUI

- Staking Probability Tab  
The tab allows a user to visualise the probability of each UTXO (unspent transaction) to stake
![Staking Probability Tab](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/dd638e51-4762-4310-9c99-cfa0192db425)
- Statusbar changes to display Staking (Icons, Information, Control)

![Screenshot_2023-10-10_11-13-51](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/1d2f5b28-d301-4b14-9382-3d1ab3b96ee4)

- Version Checking / New release available

![Screenshot_2023-10-10_11-16-25](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/6597796e-ed76-4fe3-9ca1-e43f913e2adf)

- UI notification if attempting to stake during IBD (Initial Blockchain Download)
- Add social channel links into UI

![Screenshot_2023-10-10_11-19-54](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/9628d4a7-d04b-483d-b774-61aa3804b962)


- Statusbar wallet icon to display wallet type (bip32, 39, 44).

![Screenshot_2023-10-10_11-22-47](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/92376e05-7c1c-47d0-a154-9a3007f6fa2b)
![Screenshot_2023-10-10_11-23-24](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/b3b15976-7a91-42f4-94ed-b0c79ebc34a4)
![Screenshot_2023-10-10_11-24-05](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/3527c94f-7161-43b5-adba-86efea4fc0d3)

- Include create/restore wallet wizard  
A simple wizard to step a user through the creation or restoration of a wallet

![Screenshot_2023-10-10_11-25-37](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/bc98a13b-4cba-43f9-bf08-2760ef40ae85)

- UI changes to display staking information in Tab

![Screenshot_2023-10-10_11-26-31](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/8b9f543c-1be9-41a6-a6be-07f22e6b41fc)

- UI changes to display staking status in Status bar

![Screenshot_2023-10-10_11-27-48](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/0306f9bb-67ab-490a-bc55-770bda3f74f4)
![Screenshot_2023-10-10_11-22-47](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/92376e05-7c1c-47d0-a154-9a3007f6fa2b)


### Core

- Stake modifier Cache  
The stakemodifiercache reduces the computational overhead and calls on a cache lookup before calculating a result  
- Additional logging categories for POS and Staking
- Version Checking / New release available
- Consensus
  - Add CLTV 
  - Add Height in Coinbase
  - Segwit to be activated in the near future
- HD Wallets
  - Include Bip39 (seed phase) wallets
  - Include Bip44 (coin purpose) wallets
  - Include multi language seed phases support Bip39, Bip44
- New RPC calls
  - add getinterest RPC command
  - add gethdwalletinfo RPC command
- add -stakenotify to get external stake notifications 
Allows a user to poll an external application with staking notifications
- Staking of multiple wallets  
While the wallet supports loading multiple wallets, it also allows a user to selectively determine which of those wallets will stake.
- Settings to select which wallets to stake on start up  
Save staking setting to determine which wallets will stake during start-up.

