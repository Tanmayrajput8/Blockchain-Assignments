# 🧠 Blockchain Lab Assignments

## 👤 Student Details

Name: Tanmay Rajput
Roll Number: 123B1B239
Course Name: Blockchain Lab

---

## 📌 Overview

This repository contains the implementation of all Blockchain Lab assignments.
The assignments cover the fundamental concepts of smart contract development, blockchain deployment, decentralized storage using IPFS, MetaMask wallet integration, and DAO-based governance systems.

Each assignment demonstrates practical usage of Web3 tools and technologies through hands-on implementation.

---

## 📁 Assignment Descriptions

### 🔹 Assignment 1: Smart Contract Development

In this assignment, a basic Solidity smart contract was created to store and retrieve data on the blockchain.
The objective was to understand contract structure, state variables, and function execution using Remix IDE.

Concepts Covered:

* Solidity basics
* Contract deployment using Remix
* State variables
* Getter and setter functions
* Transaction execution using MetaMask

---

### 🔹 Assignment 2: Polygon Deployment

The smart contract from Assignment 1 was deployed on the Polygon Amoy Testnet.
This assignment demonstrated how smart contracts can be deployed on alternative blockchain networks with lower transaction cost and faster execution.

Concepts Covered:

* Polygon Amoy Testnet configuration
* MetaMask network setup
* Smart contract deployment on testnet
* Transaction verification using Polygonscan

---

### 🔹 Assignment 3: Web Interface + MetaMask Integration

A simple decentralized web application (DApp) was developed using HTML, CSS, and JavaScript.
The frontend connects with MetaMask wallet and interacts with a deployed smart contract using ethers.js library.

Features Implemented:

* Wallet connection using MetaMask
* Input fields for Student ID and CID
* Smart contract function execution from frontend
* Transaction confirmation via MetaMask popup
* Data storage on Ethereum Sepolia Testnet

Concepts Covered:

* ethers.js integration
* Web3 wallet connection
* Smart contract interaction through frontend
* Transaction signing using MetaMask

---

### 🔹 Assignment 4: IPFS Integration

This assignment demonstrates decentralized file storage using IPFS Desktop application.
A project file was uploaded to IPFS and retrieved using its generated CID.
The CID was then stored on blockchain using a smart contract for verification.

CID Used:

QmTbskZChAp6maSGd4LQaoyEcaJD1A13Cgr7u79GQ4JEYc

Concepts Covered:

* IPFS file upload
* CID generation
* File retrieval using gateway link
* Blockchain storage of CID
* Decentralized storage verification

---

### 🔹 Assignment 5: DAO Smart Contract

A basic DAO smart contract was implemented that allows users to create proposals, vote on proposals, and execute decisions based on voting results.

Concepts Covered:

* Proposal creation
* Voting mechanism
* Execution of proposals
* Smart contract-based governance model

---

## 🛠️ Tech Stack Used

Solidity
Remix IDE
MetaMask
Ethers.js
HTML
CSS
JavaScript
Ethereum Sepolia Testnet
Polygon Amoy Testnet
IPFS Desktop

---

## 🚀 How to Run Each Assignment

### ▶️ Assignment 1: Smart Contract Development

1. Open Remix IDE
   https://remix.ethereum.org

2. Open the contract file

3. Compile the contract

4. Go to Deploy & Run Transactions

5. Select Environment: Browser Provider (MetaMask)

6. Connect MetaMask wallet

7. Select Sepolia Testnet network

8. Click Deploy and confirm transaction

---

### ▶️ Assignment 2: Polygon Deployment

1. Open Remix IDE

2. Compile contract file

3. Select Environment: Browser Provider (MetaMask)

4. Switch MetaMask network to Polygon Amoy Testnet

5. Deploy contract

6. Verify transaction using Polygonscan explorer

---

### ▶️ Assignment 3: Web Interface + MetaMask

1. Open assignment-3 folder

2. Run local server:

python -m http.server 3000

3. Open browser:

http://127.0.0.1:3000

4. Click Connect Wallet

5. Enter Student ID and CID

6. Confirm transaction using MetaMask

---

### ▶️ Assignment 4: IPFS File Storage

1. Open IPFS Desktop application

2. Upload project file

3. Copy generated CID

4. Open CID using browser gateway:

https://ipfs.io/ipfs/QmTbskZChAp6maSGd4LQaoyEcaJD1A13Cgr7u79GQ4JEYc

5. Store CID on blockchain using deployed smart contract

---

### ▶️ Assignment 5: DAO Smart Contract

1. Open Remix IDE

2. Compile DAO contract file

3. Deploy using MetaMask

4. Use available functions:

createProposal()

vote()

executeProposal()

5. View proposal details using getter functions

---

## ✅ Conclusion

Through these assignments, practical understanding of blockchain fundamentals was achieved including smart contract development, decentralized storage using IPFS, MetaMask wallet integration, frontend-to-blockchain communication, and DAO governance mechanisms.

These implementations demonstrate the working of decentralized applications using modern Web3 technologies.
