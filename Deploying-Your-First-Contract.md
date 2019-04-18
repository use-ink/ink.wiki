This guide will show you how you can use Substrate and the contract module to deploy and interact with your first smart contract.

## Prerequisites

To follow this guide, you will need to set up some stuff on your computer.

### Substrate
To get started, you need to make sure your computer is set up to build and run Substrate.

If you are using OSX or most popular Linux distros, you can do that with a simple one-liner:

```bash
curl https://getsubstrate.io -sSf | bash
```

In addition to installing prerequisite libraries, this command will also install the `substrate` command to your path so that you can start a substrate node easily.

If you are using another operating system, like Windows, follow the installation instructions on the [Substrate readme](https://github.com/paritytech/substrate#61-hacking-on-substrate).

### Wasm Utilities

Smart contracts in Substrate are compiled to WebAssembly (Wasm). To manipulate these files for use on Substrate, you will need to install some Wasm utilities:

* [Binaryen](https://github.com/WebAssembly/binaryen)
* [Wabt](https://github.com/WebAssembly/wabt)
* [Parity wasm-utils](https://github.com/paritytech/wasm-utils)

Depending on your operating system, the installation instruction may be different, but for OSX:

```bash
brew install binaryen
brew install wabt
cargo install pwasm-utils-cli --bin wasm-prune
```

We will be using `wasm2wat` (wabt), `wat2wasm` (wabt), `wasm-opt` (binaryen), and `wasm-prune` (wasm-utils) later in the guide.

### PSDL CLI

The final tool we will be installing is the pDSL command line utility which will make setting up Substrate smart contract projects easier.

You can install the utility using Cargo with:

```bash
cargo install --force --git https://github.com/Robbepop/pdsl cargo-pdsl
```

You can then use `cargo-pdsl --help` to start exploring the commands made available to you.  
> **Note**: `cargo-pdsl` is under heavy development and many of its commands are not implemented, yet!

## Starting Your Node

After successfully installing `substrate`, you can start a local development chain by running:

```bash
substrate --dev
```

> **Note:** If you have run this command in the past, you probably want to purge your chain so that you run through this tutorial with a clean slate. You can do this easily with `substrate purge-chain --dev`.

You should start to see blocks being produced by your node in your terminal.

You can interact with your node using the Polkadot UI:

https://polkadot.js.org/apps/

> **Note:** You will need to use Google Chrome to have this site interact with your local node. The Polkadot UI is hosted on a secure server, and your local node is not, which may cause compatibility issues on Firefox or Linux based Chromium. The other option is to [clone and run the Polkadot UI locally](https://github.com/polkadot-js/apps).

If you go into the **Explorer** tab of the UI, you should also see blocks being produced!

## Creating the Flipper "Hello World" Contract

This guide will not teach you about developing smart contracts on Substrate. For that, you can look at our [Substrate Smart Contract Development Tutorial](Writing-Your-First-Contract).

Instead, we will use pDSL CLI to automatically generate a Flipper contract, which is about as simple of a smart contract we can build on the platform.

Make sure you are in your working directory, and then run:

TODO: Update the command, or update the way we initialize a contract.

```bash
cargo-pdsl contract new flipper
```

This will create a new folder named `flipper` which we will explore briefly.

### Flipper Source Code

The pDSL CLI automatically generates the source code for the Flipper contract. You can find it at `flipper/src/lib.rs`.

```rust
#![no_std]

use pdsl_core::storage;
use pdsl_lang::contract;

contract! {
    /// This simple dummy contract has a `bool` value that can
    /// alter between `true` and `false` using the `flip` message.
    /// Users can retrieve its current state using the `get` message.
    struct Flipper {
        /// The current state of our flag.
        value: storage::Value<bool>,
    }

    impl Deploy for Flipper {
        /// Initializes our state to `false` upon deploying our smart contract.
        fn deploy(&mut self) {
            self.value.set(false)
        }
    }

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
}
```

The source code _should_ be readable as is, but if you want to dive deeper into smart contract development on Substrate, check out the [Substrate Smart Contract Development Tutorial](Writing-Your-First-Contract).

### Compiling To Wasm

The other relevant file automatically generated for you is the `flipper/build.sh` script:

```bash
#!/bin/bash

PROJNAME=flipper

CARGO_INCREMENTAL=0 &&
cargo +nightly build --release --features generate-api-description --target=wasm32-unknown-unknown --verbose &&
wasm2wat -o target/$PROJNAME.wat target/wasm32-unknown-unknown/release/$PROJNAME.wasm &&
cat target/$PROJNAME.wat | sed "s/(import \"env\" \"memory\" (memory (;0;) 2))/(import \"env\" \"memory\" (memory (;0;) 2 16))/" > target/$PROJNAME-fixed.wat &&
wat2wasm -o target/$PROJNAME.wasm target/$PROJNAME-fixed.wat &&
wasm-opt -Oz target/$PROJNAME.wasm -o target/$PROJNAME-opt.wasm
wasm-prune --exports call,deploy target/$PROJNAME-opt.wasm target/$PROJNAME-pruned.wasm
```

This file will be used to compile the Flipper source code to WASM. You can see that it depends on the Wasm utilities we installed earlier.

> **Note:** One line in this script we should call out is:
>
>```bash
> cat target/$PROJNAME.wat | sed "s/(import \"env\" \"memory\" (memory (;0;) 2))/(import \"env\" \"memory\" (memory (;0;) 2 16))/" > target/$PROJNAME-fixed.wat &&
> ```
> 
> TL;DR, this line is adding a maximum size to the Wasm memory declaration, which by default is not included.
>
> WebAssembly modules can use two parameters to specify how much memory it wants:
>
> 1. Initial Size - the size of the memory when it is first imported.
> 2. Maximum Size - the maximum size the memory can grow to.
>
> It is encoded like:
>
> ```
> (import "env" "memory" (memory <initial> <maximum>))
> ```
>
> Maximum can be absent in this case it is implicitly set to 4GB.

To compile the smart contract, we need to make the build script executable with `chmod` and then we can run it:

```bash
chmod +x build.sh
./build.sh
```

If all goes well, you should see a `target` folder being created with 5 relevant files corresponding to the steps in the script:

```
flipper.wat
flipper-fixed.wat
flipper.wasm
flipper-opt.wasm
flipper-pruned.wasm
```

The final, optimized `flipper-pruned.wasm` file is what we will actually deploy to our substrate chain.

## Deploying Your Contract

Now that we have generated a Wasm binary from our source code, we want to deploy this contract onto our Substrate blockchain.

Smart contract deployment on Substrate is a little different than on traditional smart contract blockchains like Ethereum.

Whereas a completely new blob of smart contract source code is deployed each time you push a contract to Ethereum, Substrate opts to optimize this behavior. For example, the standard ERC20 token has been deployed to Ethereum thousands of times, sometimes only with changes to the initial configuration (through the Solidity `constructor` function). Each of these instances take up space on Ethereum equivalent to the contract source code size, even though no code was actually changed.

In Substrate, the contract deployment process is split into two halves:

1. Putting your code on the blockchain
2. Creating an instance of your contract

With this pattern, contract code like the ERC20 standard can be put on the blockchain a single time, but instantiated any number of times. Not only does this save space, but it also enables smart contract source code to be updated, for instance due to a security issue, and for all dependent instantiations to automatically get upgraded.

> **Note:** Smart contract upgrades can be managed through an on-chain governance system (either provided by the SRML or your own creation), and is an optional feature that you can chose to include or not.

### Putting Code on the Blockchain

With your Substrate development node running, you can go back to the [Polkadot UI](https://polkadot.js.org/apps/) where you will be able to interact with your blockchain.

Open the **Extrinsics** section in one browser tab, and the **Explorer** section in another.

In the **Extrinsics** tab, select an account with some account balance like Alice. In _submit the following extrinsic_, select **contract > putCode(gas_limit,code)**. Set the gas limit to `500,000`, and using the file selector, upload the `flipper-opt.wasm` file in the code section.

When you press **Submit Transaction**, you should see that once a new block is formed, an extrinsic event is emitted with `contract.codeStored`. To look at this event, we go to the **Explorer** tab where we can find the code hash pointing to our contract source code:

> contract.CodeStored 
> Code with the specified hash has been stored.
> Hash: `0x0716f7076ef357baac9eb3ca79c45b557e6d087f47270710c966c2bd2e3fc890`

Assuming that you have generated the exact same Wasm file as being generated at the time of writing, your code hash should be the same as it is simply the hash of the Wasm code stored on chain.

### Creating an Instance of Your Contract

Like Ethereum, smart contracts exist as an extension of the account system on the blockchain. Thus creating an instance of this contract will create a new `AccountId` which will store any balance managed by the smart contract and allow us to interact with the contract.

Let's jump back to the **Extrinsics** tab, where we will now create an instance of this smart contract.

Call the **contract > create(endowment, gas_limit, code_hash, data)** function with the following settings:

* `endowment`: 1000
* `gas_limit`: 500,000
* `code_hash`: < code_hash >
* `data`: 0x

> **Note:** As mentioned earlier, contract creation involves creation of a new Account. As such, you must be sure to give the contract account at least the existential deposit defined by your blockchain. This is why we set the `endowment` to `1000`.

When you press **Submit Transaction**, you should see a flurry of events appear including the creation of a new AccountId:

> balances.NewAccount 
> A new account was created.
> AccountId: `5HDF3VYQ5fe69j4oLNugjRiTJRSHLJdLsewRDbFvnGu8NbEa`
> Balance: `1000`


## Calling Your Contract

```javascript
> "flip".split('').map(l => l.charCodeAt())

[102, 108, 105, 112]
```

...

* `get` -> `0xfe4a4425`
* `flip` -> `0x39db978c`

---

## Reading Your Contract's Storage

TODO: everything

**In Progress**