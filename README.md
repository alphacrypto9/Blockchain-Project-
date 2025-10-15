# Blockchain-Project-
This is my first blockchain development project — a simple decentralized application (dApp) built using smart contracts. The goal of this project is to learn and demonstrate blockchain fundamentals, including:  How smart contracts work  How tokens are created and transferred  How users can interact with decentralized systems
blockchain-project/
blockchain-project/
│
├── contracts/          # Smart contracts written in Solidity
│   └── MyToken.sol     # Example ERC20-like token contract
│
├── scripts/            # Deployment and interaction scripts
│   └── deploy.js
│
├── frontend/           # Frontend code (HTML, React, or JS)
│   └── index.html
│
├── test/               # Smart contract test scripts
│   └── test_MyToken.js
│
├── README.md           # Project documentation (this file)
└── package.json        # Project dependencies (if using Hardhat or Node)
Smart Contract 
Solidity

// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract MyToken {
    string public name = "MyToken";
    string public symbol = "MTK";
    uint8 public decimals = 18;
    uint public totalSupply = 1000000 * 10 ** uint(decimals);
    mapping(address => uint) public balanceOf;

    constructor() {
        balanceOf[msg.sender] = totalSupply;
    }

    function transfer(address _to, uint _value) public returns (bool success) {
        require(balanceOf[msg.sender] >= _value, "Not enough balance");
        balanceOf[msg.sender] -= _value;
        balanceOf[_to] += _value;
        return true;
    }
}
