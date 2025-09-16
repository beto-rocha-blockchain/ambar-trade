# Ambar-Trade

Ambar-Trade is an *energy tokenization* platform, created for Stellar's Meridian Hackathon.
The goal is to deliver a system where tokens represent electrical energy, backed by the **PLD (Settlement Price of Differences)** defined by **CCEE (Electric Energy Trading Chamber)**.

The project includes smart contracts developed in **Rust** and compiled to **WebAssembly (WASM)**, a **React frontend**, and an **oracle** responsible for updating the token price based on the PLD.

---

## 📏 Table of Contents

* [Overview](#overview)
* [Motivation](#motivation)
* [Architecture](#architecture)
* [Features](#features)
* [Technologies](#technologies)
* [Installation & How to Run](#installation--how-to-run)
* [Contract & Oracle](#contract--oracle)
* [Frontend](#frontend)
* [Development](#development)
* [Testing](#testing)
* [Contributing](#contributing)
* [License](#license)
* [Authors](#authors)

---

## 🔎 Overview

Ambar-Trade enables:

* Tokenization of electrical energy, enabling digital trading.
* Ensuring that the token value is always **tied to the PLD** defined by CCEE.
* Providing transparency, security, and automation through **smart contracts**.

---

## 🎯 Motivation

* Lack of liquidity and transparency in energy market prices.
* Need for digital assets that reflect real and regulated values.
* Exploration of **real asset tokenization** opportunities within the Web3 ecosystem.

---

## 🏗 Architecture

1. **Smart Contracts**

   * Developed in Rust, compiled to WebAssembly, running on the **Stellar/Soroban network**.

2. **Price Oracle**

   * Periodically collects PLD data from CCEE and updates the contract with the latest value.

3. **React Frontend**

   * User interface for interaction: issuance, balance and price queries, transfers.

4. **Deploy / Initialization Scripts**

   * Facilitate contract deployment and oracle setup.

---

## ⚡ Features

* Issuance of tokens backed by PLD.
* Token transfers between users.
* Real-time token price queries.
* Automated oracle for price updates.
* User-friendly web interface for interaction.

---

## 🔧 Technologies

| Layer           | Technologies                        |
| --------------- | ----------------------------------- |
| Smart Contracts | Rust, WebAssembly, Soroban/Stellar  |
| Oracle          | Shell Scripts, PLD data integration |
| Frontend        | React, HTML, CSS, JS                |
| Infrastructure  | Node.js, Cargo, Stellar SDK         |

---

## 🚀 Installation & How to Run

### Prerequisites

* [Rust](https://www.rust-lang.org/)
* [Cargo](https://doc.rust-lang.org/cargo/)
* [Node.js](https://nodejs.org/) (npm or yarn)
* **Stellar / Soroban Testnet** account/configuration
* Access to **CCEE PLD** data source

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/gabgmont/ambar-trade.git
   cd ambar-trade
   ```

2. Install frontend dependencies:

   ```bash
   cd frontend
   npm install
   ```

3. Compile the contracts:

   ```bash
   cd contracts
   cargo build --target wasm32-unknown-unknown --release
   ```

4. Deploy the contracts and configure the oracle:

   ```bash
   ./scripts/deploy_oracle.sh
   ./scripts/init_oracle.sh
   ```

5. Start the frontend:

   ```bash
   cd frontend
   npm start
   ```

---

## 📡 Contract & Oracle

* The contracts store and manage the token logic tied to PLD.
* The oracle collects the PLD value from CCEE and sends updates to the contract.
* Error handling is implemented for data source failures or unavailability.

---

## 💻 Frontend

* Web interface for:

  * Viewing token balances.
  * Minting and transferring tokens.
  * Tracking updated price and history.
* Integration with Stellar wallets (Soroban network).

---

## 🧦 Testing

* **Contracts**: unit tests in Rust.
* **Oracle**: data input simulations.
* **Frontend**: interface and integration testing.

---

## 🤝 Contributing

1. Open an *issue* with suggestions or bugs.
2. Fork the repository.
3. Create a branch (`feature/my-feature`).
4. Make clear and objective commits.
5. Open a Pull Request explaining your changes.

---

## 📜 License

This project is licensed under the **MIT** license.
See the [LICENSE](LICENSE) file for more information.

---

## 👤 Authors

* Gabriel Monteiro - [@gabgmont](https://github.com/gabgmont)
* Beto Rocha - [@beto-rocha-blockchain](https://github.com/beto-rocha-blockchain)
* Patricia Sirvarolli - [@psirvarolli](https://github.com/psirvarolli)
