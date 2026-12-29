<div align="center">

<img src=".github/banner.svg" alt="Bank Management System: A console banking exercise in Java" width="100%">

<h3>A menu-driven bank account program for the Java console.</h3>

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square" alt="Java">
  <img src="https://img.shields.io/badge/interface-console-blue?style=flat-square" alt="interface console">
  <img src="https://img.shields.io/badge/type-school_exercise-lightgrey?style=flat-square" alt="type school exercise">
</p>

</div>

---

An object-oriented programming exercise. It models **savings and checking accounts**, with balances shown in Birr. Data lives in memory and is lost when the program exits.

## Features

- Create a savings or checking account.
- Withdraw, deposit and transfer between accounts.
- Checking accounts have an overdraft limit, handled by a subclass.
- Display account information.

## Getting started

```bash
javac Summary/*.java
java Summary.Summary
```

## Repository

```text
Summary/
  Account.java    base account: deposit, withdraw, transfer
  CAccount.java   checking account with overdraft
  Summary.java    console menu and entry point
```

<div align="center"><br><sub>Java OOP practice</sub></div>
