Welcome to the ink! wiki

Here you can lean how to write **WebAssembly** (**Wasm**) smart contracts for [Substrate] block chains using the [SRML contracts] runtime module.

ink! is Parity's answer on how to write smart contracts and is an embedded domain specific language (eDSL) based on the Rust programming language.
The main goals of ink! are user friendliness, conciseness as well as efficiency.

## Abstraction Layers

ink! offers three different layers of abstractions to write smart contracts in.

- [Core][Core Docs]
    - **Users:** Not user friendly, low-level abstraction, provides most freedom in writing a smart contract.
    - Provides data structures that can operate on contract storage, such as `storage::Vec`.
    - Implements a storage allocator infrastructure and environment definitions to interoperate with [SRML contracts].
- [Model][Model Docs]
    - **Users:** Users have to be proficient in Rust to make use of this abstraction.
    - Data structures modeling smart contracts virtually.
    - Provide clean way to specify smart contract dispatch for messages and deployment.
- Lang
    - **Users:** Beginner friendly abstraction to write Wasm smart contract.
    - Provides clean, concise and robust way to specify Wasm smart contracts.
    - Helps in communicating Wasm interfaces and remote calls.

## Want to write smart contracts?

- Examples
    - [Erc20 Token][Erc20 Lang Example]
- Tutorial
    - [Writing Your First Contract](Writing-Your-First-Contract)
    - [Deploying Your First Contract](Deploying-Your-First-Contract)

[Substrate]: https://github.com/paritytech/substrate
[SRML contracts]: https://github.com/paritytech/substrate/tree/master/srml/contract
[Core Docs]: https://paritytech.github.io/ink/ink_core/index.html
[Model Docs]: https://paritytech.github.io/ink/ink_model/index.html
[Erc20 Lang Example]: https://github.com/paritytech/ink/blob/master/examples/lang/erc20/src/lib.rs