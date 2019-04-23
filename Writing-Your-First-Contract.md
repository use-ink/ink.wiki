This guide will cover the basics of smart contract development on Substrate using ink!.

## ink!

ink! is an [eDSL](https://wiki.haskell.org/Embedded_domain_specific_language) to write WebAssembly based smart contracts in the Rust programming language.

ink! exists at 3 different layers:

* Core: The core utilities used to write smart contracts.
* Model: Medium-level abstractions to write smart contracts heavily inspired by [Fleetwood](https://github.com/paritytech/fleetwood).
* Language (Lang): The actual eDSL based on ink! Core and ink! Model to provide a user friendly interface to writing smart contract code.

The Language layer of ink! relies on a single, heavy macro called `contract!`. At compile time, this macro expands to generate code at the Model and Core level. For the purposes of this guide, we will be focusing on the Language layer of ink! where we expect most contract development to take place.

## Skeleton of a Smart Contract

Let's take a look at a high level what is available to you when developing a smart contract using the ink!:

```rust
#![no_std]

// Import to interact with contract storage
use ink_core::storage;
// Import the `contract!` macro
use ink_lang::contract;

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

The entire ink! smart contract is built off of a `struct` which defines your contract storage.

Here is how you would store some simple values in storage:

```rust
contract! {
    struct MyContract {
        // Store a bool
        my_bool: storage::Value<bool>,
        // Store some number
        my_number: storage::Value<u32>,
    }
    ...
}
```

Contract storage like `storage::Value<T>` is allowed to be generic over types that are encodable and decodable which includes the most common types such as `bool`, `u{8,16,32,64,128}` and `i{8,16,32,64,128}`, `AccountId`, `Balance` as well as tuples and arrays.

```rust
// Note that you will need to import `AccountId` and/or `Balance` to use them
use ink_core::env::{AccountId, Balance};

contract! {
    struct MyContract {
        // Store some AccountId
        my_address: storage::Value<AccountId>,
        // Store some Balance
        my_balance: storage::Value<Balance>,
    }
    ...
}
```

You can also store some more complex values like `String` or a mapping:

```rust
use ink_core::env::{AccountId, Balance};
// Note that you will need to import the `String` type to use it
use ink_core::memory::string::String;

contract! {
    struct MyContract {
        // Store a string
        my_string: storage::Value<String>,
        // Store a key/value map; AccountId -> Balance
        my_map: storage::HashMap<AccountId, Balance>,
    }
    ...
}
```

## Contract Deployment

Every ink! smart contract must implement the `Deploy` trait which consists of a single function, `deploy`, which is run once when a contract is created.

```rust
contract! {
    struct MyContract {
        ...
    }

    impl Deploy for MyContract {
        fn deploy(&mut self) {
            // Deployment logic that runs once upon contract creation
        }
    }
}
```

> **Note:** If you are familiar with Solidity, this is similar to the `constructor` function, however in ink!, `deploy` is not optional.

> **Note:** `deploy` can take an arbitrary number of parameters. If you wish to deploy a contract using multiple paramters you can do that like this:

```rust
contract! {
    struct MyContract {
        ...
    }

    impl Deploy for MyContract {
        fn deploy(&mut self, a: bool, b: i32) {
            // Deployment logic that runs once upon contract creation using `a` and `b`
        }
    }
}
```

> **Note:** Parameter types of `deploy` and other contract messages are very restricted. We currently only allow users to pass primitives such as `bool`, `u{8,16,32,64,128}`, `i{8,16,32,64,128}` as well as SRML primitives such as `AccountId` and `Balance`.

### MUST Initialize Value State

In order to correctly access and interact with `Value` in your storage, your `deploy` function must initialize the state of each `storage::Value` item you declared.

**IMPORTANT: If you do not initialize your `storage::Value` items before using them, your contract will panic!**

```rust
contract! {
    struct MyContract {
        // Store a bool
        my_bool: storage::Value<bool>,
        // Store a key/value map
        my_map: storage::HashMap<AccountId, Balance>,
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
        /// Allows the user to initialize `my_number` with an input value
        fn deploy(&mut self, init_value: u32) {
            self.my_number.set(init_value);
        }
    }
    ...
}
```

### Contract Caller

When developing a smart contract, you always have access to the contract caller through an environment variable `env.caller()`. This can be used a number of different ways, such as defining a contract owner during contract deployment:

```rust
contract! {
    struct MyContract {
        // Store a number
        owner: storage::Value<AccountId>,
    }

    impl Deploy for MyContract {
        /// Allows the user to initialize `owner` with the contract caller
        fn deploy(&mut self) {
            self.owner.set(env.caller());
        }
    }
    ...
}
```

## Contract Functions

If you have made it this far, it is time to actually start writing the meat of your contract.

All of your contract functions go into an implementation of your contract's `struct`:

```rust
impl MyContract {
    // Public and Private functions can go here
}
```

### Public and Private Functions

As a stylistic choice, we recommend breaking up your implementation definitions for your private and public functions:

```rust
impl MyContract {
    // Public functions go here
    pub(external) fn my_public_function(&self) {
        ...
    } 
}

impl MyContract {
    // Private functions go here
    fn my_private_function(&self) {
        ...
    }
}
```

Note that all public functions are prefixed with not only `pub` but `pub(external)`. Marking a function as `pub` will do normal Rust things, but will not be good enough to make the function callable using Substrate smart contract platform. TODO: Review me

### Mutable and Immutable Functions

You may have noticed that the function templates included `self` as the first parameter of the contract functions. It is through `self` that you gain access to all your contract functions and storage items.

If you are simply reading from the contract storage, you only need to pass `&self`. But if you want to modify storage items, you will need to explicitly mark it as mutable, `&mut self`.

```rust
impl MyContract {
    // Public functions go here
    pub(external) fn my_getter(&self) -> u32{
        *self.my_number
    } 

    pub(external) fn my_setter(&mut self, some_value: u32) {
        self.my_number = some_value;
    }
}
```

## The Flipper Contract

We now have all the tools needed to build our first smart contract. A simple flipper contract, which stores a boolean value and allows you to "flip" it.

Let's build it starting from our skeleton:

```rust
#![no_std]

use ink_core::storage;
use ink_lang::contract;

contract! {
    struct Flipper {
        // Contract Storage
    }

    impl Deploy for Flipper {
        fn deploy(&mut self) {
            // Deployment logic that runs once upon contract creation
        }
    }

    impl Flipper {
        // Public/Private Function Definitions
    }
}
```

Let's quickly add our boolean to storage and set an initial value:

```rust
struct Flipper {
    /// Store a bool
    value: storage::Value<bool>,
}

impl Deploy for Flipper {
    /// Initializes our state to `false` upon deploying our smart contract.
    fn deploy(&mut self) {
        self.value.set(false);
    }
}
```

Then all we have left to write is a simple function that flips the value of this boolean; remember that this function will modify storage. We can also add a function to get the value that will not.

```rust
impl Flipper {
    /// Flips the current state of our smart contract.
    pub(external) fn flip(&mut self) {
        if *self.value {
            self.value.set(false)
        } else {
            self.value.set(true)
        }
    }

    /// Returns the current state.
    pub(external) fn get(&self) -> bool {
        *self.value
    }
}
```

We will leave it to the reader to put these code snippets together.

## Building Your Contract

Up until now, we have just been working with code snippets, but not actually compiling anything.

There is a more comprehensive guide on deploying your...

TODO: Should we repeat this content here? Make it part of the prerequisite?

## The ERC-20 Token Contract

Okay, now it's time to graduate. To end this guide, we will go through the steps required to build an ERC-20 token on Substrate using ink!. We will start by building a basic, transferrable token, and leave it to the reader to implement allowances and on-behalf-of transfers.

For reference, we have designed this smart contract after the OpenZeppelin implementation of the ERC-20 standard.

### Imports

Our initial imports will give a small hint as to what will come in the next sections.

```rust
#![no_std]

use ink_core::storage;
use ink_lang::contract;

use ink_core::env::{AccountId, Balance};
```

Not much to say here, so let's move on!

### Storage and Initialization

Let's start by implementing our basic storage items:

1. `total_supply` - A value which tracks the total number of tokens the contract manages.
2. `balances` - A mapping from an account to their token balance.

We also need to initialize our total supply, which we will do in two steps:

1. Set the `total_supply` to zero.
2. Mint the initial supply of tokens to the contract creator.

```rust
contract! {
    /// The storage items for a typical ERC20 token implementation.
    struct Erc20 {
        /// All tokens tracked by the contract.
        total_supply: storage::Value<Balance>,
        /// All tokens owned by an acoount ID.
        balances: storage::HashMap<AccountId, Balance>,
    }

    impl Deploy for Erc20 {
        fn deploy(&mut self, init_value: Balance) {
            // We have to set total supply to `0` in order to initialize it.
            // Otherwise accesses to total supply will panic.
            self.total_supply.set(0);
            // Give initial token supply to the contract creator.
            self.mint_for(env.caller(), init_value);
        }
    }
    ...
}
```

You can see that we have used a `mint_for()` function which we will define in the next section.

### Functions

Now we can start to implement the core functions of our contract. Let's start by creating simple getters to access our storage items.

```rust
impl Erc20 {
    /// Returns the total number of tokens in existence.
    pub(external) fn total_supply(&self) -> Balance {
        *self.total_supply
    }

    /// Returns the balance of the given account ID.
    pub(external) fn balance_of(&self, owner: AccountId) -> Balance {
        *self.balances.get(&owner).unwrap_or(&0)
    }
}
```

There are a few things to note here. First, remember that we need to de-reference the value when we return it. Second, take note that we handle the returning of a user balance in a special manner. By using `unwrap_or()` we can handle returning the balance for users whose balances have not been set yet. Esentially, we are setting the default balance of a user to zero.

Now we can add the main transfer function to our contract:

```rust
impl Erc20 {
    ...
    /// Transfers token from the sender to the `to` account ID.
    pub(external) fn transfer(&mut self, to: AccountId, value: Balance) -> bool {
        self.balances[&from] -= value;
        self.balances[&to] += value;
        true
    }
}
```

---

**In Progress** 