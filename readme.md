# Solana Turbin3 Prerequisites - Rust

This project contains the Rust implementation of the Turbin3 Builders Cohort enrollment prerequisites. It demonstrates core Solana development skills including keypair management, token transfers, and on-chain program interactions.

## What This Does

This codebase provides a series of test functions that:

1. **Generate Solana Keypairs** - Creates new wallets and saves them in JSON format
2. **Convert Wallet Formats** - Converts between Solana's byte array format and Phantom wallet's Base58 encoding
3. **Request Devnet Airdrops** - Claims test SOL tokens from Solana's devnet faucet
4. **Transfer SOL** - Sends SOL between wallets on devnet
5. **Empty Wallets** - Transfers entire wallet balance to another address
6. **Submit Enrollment Proof** - Interacts with the Turbin3 enrollment smart contract to prove prerequisite completion by minting an NFT

