# Erdstall TypeScript SDK

The Erdstall SDK lets any client or server application interact with an Erdstall network.
Erdstall can be thought of as a sub-network to the Ethereum network to increase transaction throughput, decrease costs and offer almost instant processing of transactions (unlike the seconds to minutes one has to wait for blocks to be mined on Ethereum).
More background information can be found in the [respective README section](https://github.com/perun-network/erdstall-ts-sdk#background).

## End-2-End Integration Test

The SDK's tests contain an end-2-end integration test, which also serves as a user guide on how to use the SDK.
The end-2-end test can be found in file [`src/e2e/sdk_remote_integration.spec.ts`](https://github.com/perun-network/erdstall-ts-sdk/blob/main/src/e2e/sdk_remote_integration.spec.ts).

### System Overview

The end-2-end test is not self-contained as it needs a running instance of an Ethereum test blockchain ([Ganache](https://github.com/trufflesuite/ganache)) and a running Erdstall operator.

TODO: insert system diagram with a short description

### Setup

We use `yarn` for package management. Run `yarn` to install the SDK's dependencies. The SDK's devDependencies contain the [Ganache](https://github.com/trufflesuite/ganache) test blockchain. The npm package `ganache-cli` provides the respective command. Also run `yarn build` to transpile the TypeScript sources.

Our core Erdstall source code is currently not open source, so please contact us for your private access to binary versions of the operator.
We provide a special `walkthrough-operator` which starts a test Ethereum blockchain using `ganache-cli`, deploys the Erdstall smart contracts to it and prefunds the accounts used in the end-2-end test with ether. It is specifically designed to be started from the end-2-end test.

### Run

To run the end-2-end test, set the environment variable `ERDSTALL_EXE` to the path of the `walkthrough-operator` and run
```sh
ERDSTALL_EXE=path/to/walkthrough-operator yarn test:e2e
```