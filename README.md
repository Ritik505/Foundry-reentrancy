# Reentrancy Attack using Foundry

## Overview
This project demonstrates a real-world reentrancy vulnerability in Solidity, how it can be exploited, and how to fix it.

## Contracts
- VulnerableBank.sol → vulnerable contract
- Attacker.sol → exploit contract
- SecureBank.sol → fixed contract

## Attack Flow
1. User deposits ETH
2. Attacker calls withdraw()
3. Contract sends ETH before updating balance
4. Attacker re-enters withdraw()
5. Drains funds

## Fix
- Checks-Effects-Interactions pattern
- ReentrancyGuard

## Testing
- Foundry tests simulate attack
- Verified exploit success
- Verified fix prevents attack

## Key Learning
Smart contracts must never trust external calls before updating state.
