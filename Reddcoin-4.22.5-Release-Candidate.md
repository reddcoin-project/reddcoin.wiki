# Reddcoin 4.22.5 Release Candidate Guide

This document outlines some of the upcoming Reddcoin Core 4.22.5 release features.

## History

Reddcoin 4.22.5 is a rebase of Reddcoin code onto a fork of Bitcoin v22.0 Core.  
The various components that make up Reddcoin have been incorporated into code to improve the over all user experience and improve the security of user funds.

## Features

### GUI

- Staking Probability Tab
![Screenshot_2023-10-10_11-12-10](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/dd638e51-4762-4310-9c99-cfa0192db425)
- UI changes to display Staking (Icons, Information, Control)
- Version Checking / New release available
- UI notification if attempting to stake during IBD (Initial Blockchain Download)
- Add social channel links into UI
- Statusbar wallet icon to display wallet type (bip32, 39, 44).
- Include create/restore wallet wizard
- UI changes to display staking information in Tab
- UI changes to display staking status in Status bar

### Core

- Stake modifier Cache
- Additional logging categories for POS and Staking
- Version Checking / New release available
- Add CLTV 
- Add Height in Coinbase
- Include Bip39 (seed phase) wallets
- Include multi language seed phases support Bip39
- Include Bip44 (coin purpose) wallets
- add getinterest RPC command
- add -stakenotify to get external stake notifications 
- Staking of multiple wallets
- Settings to select which wallets to stake on start up

