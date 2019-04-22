Frequently Asked Questions
===

This page will answer a number of common questions you may have when starting to build smart contracts for Substrate using ink!

## The ink! Test Environment

Ink provides a test environment ([test_env](https://github.com/paritytech/ink/blob/master/core/src/env/test_env.rs)) which is used to simulate contract execution off-chain.

TODO: Elaborate.

## Running Off-Chain Tests

When building a smart contract with ink, you can define a set of tests that can be run using the off-chain test environment.

For example, in the minimal [flipper contract](https://github.com/paritytech/ink/blob/master/examples/lang/flipper/src/lib.rs), you can find a small off-chain test at the bottom of the contract.

To run this test, type the following command:

```bash
cargo test --features test-env
```
