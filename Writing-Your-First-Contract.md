This guide will cover the basics of smart contract development on Substrate using the Parity Domain Specific Language (PDSL).

## PDSL

The PDSL is an [eDSL](https://wiki.haskell.org/Embedded_domain_specific_language) to write WebAssembly based smart contracts in the Rust programming language.

The PDSL exists at 3 different layers:

* Core: The core utilities used to write smart contracts.
* Model: Medium-level abstractions to write smart contracts heavily inspired by [Fleetwood](https://github.com/paritytech/fleetwood).
* Language (Lang): The actual eDSL based on the PDSL Core and PDSL Model to provide a user friendly interface to writing smart contract code.

The Language layer of the PDSL relies on a single, heavy macro called `contract!`. At compile time, this macro expands to generate code at the Model and Core level. For the purposes of this guide, we will be focusing on the Language layer of the PDSL where we expect most contract development to take place.

## Skeleton of a Smart Contract

Let's take a look at a high level what is available to you when developing a smart contract using the PDSL:

```rust
#![no_std]

// Import to interact with contract storage
use pdsl_core::storage;
// Import the `contract!` macro
use pdsl_lang::contract;

// The code for your contract will live entirely in the `contract!` macro
contract! {
    struct ContractName {
        // Contract Storage
    }

    impl Deploy for ContractName {
        fn deploy(&mut self) {
            // Deployment logic that runs once upon contract creation
        }
    }

    impl ContractName {
        // Public/Private Function Definitions
    }
}
```

Let's walk through each part of the contract structure.

## Contract Storage

The entire PDSL smart contract is built off of a `struct` which defines your contract storage.

Here is how you would store some simple values in storage:

```rust
contract! {
    struct SimpleContract {
        // Store a bool
        my_bool: storage::Value<bool>,
        // Store some number
        my_number: storage::Value<u32>,
    }
    ...
}
```

Contract storage gives you access to store Rust primitives `bool`, `u{8,16,32,64,128}` and `i{8,16,32,64,128}`.

The contract storage also supports two common Substrate primitives: `Address` and `Balance`.

```rust
// Note that you will need to import `Address` and/or `Balance` to use them
use pdsl_core::env::{Address, Balance};

contract! {
    struct SRMLContract {
        // Store some Address
        my_address: storage::Value<Address>,
        // Store some Balance
        my_balance: storage::Value<Balance>,
    }
    ...
}
```

You can also store some more complex values like `String` or a mapping :

```rust
use pdsl_core::env::{Address, Balance};
// Note that you will need to import the `String` type to use it
use pdsl_core::memory::string::String;

contract! {
    struct FancyContract {
        // Store a string
        my_string: storage::Value<String>,
        // Store a key/value map; Address -> Balance
        my_map: storage::HashMap<Address, Balance>,
    }
    ...
}
```

Some other common storage structures like vectors and tuple are **not** available yet, but [will be added in the future](https://github.com/Robbepop/pdsl/issues/39).

## Contract Deployment

Every PDSL smart contract must implement the `Deploy` trait which consists of a single function, `deploy()`, which is run once when a contract is created.

```rust
contract! {
    struct ContractName {
        ...
    }

    impl Deploy for ContractName {
        fn deploy(&mut self) {
            // Deployment logic that runs once upon contract creation
        }
    }
}
```

> **Note:** If you are familiar with Solidity, this is similar to the `constructor()` function, however in the PDSL, `deploy()` is not optional.

### MUST Initialize Value State

In order to correctly access and interact with `Value` in your storage, your `deploy()` function must initialize the state of each `Value` storage item you declare.

**IMPORTANT: If you do not initialize your values before using them, your contract will panic!**

```rust
contract! {
    struct MyContract {
        // Store a bool
        my_bool: storage::Value<bool>,
        // Store a key/value map
        my_map: storage::HashMap<Address, Balance>,
    }

    impl Deploy for MyContract {
        /// Initializes our state to `false` upon deploying our smart contract.
        fn deploy(&mut self) {
            self.my_bool.set(false);
        }
    }
    ...
}
```

### Deployment Variables

You can also deploy a contract with some configurable parameters so that users can customize the contract they are instantiating.

```rust
contract! {
    struct MyContract {
        // Store a number
        my_number: storage::Value<u32>,
    }

    impl Deploy for MyContract {
        /// Initializes our state to `false` upon deploying our smart contract.
        fn deploy(&mut self, init_value: u32) {
            self.my_bool.set(u32);
        }
    }
    ...
}
```

TODO: Write about creating a contract with some deployment parameters.

---

**In Progress** 