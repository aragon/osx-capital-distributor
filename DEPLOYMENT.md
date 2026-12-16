# Deploy Capital Distributor

[Deploy.s.sol](./script/Deploy.s.sol) publishes a plugin repository and creates a DAO with [Capital Distributor](./src/CapitalDistributorPluginSetup.sol) and an Admin plugin. The account you set as `ADMIN_OWNER` controls the Admin plugin.

## Configure the script

Follow the [build instructions](./README.md#local-development), then copy [`.env.example`](./.env.example) to a local `.env`. Use the OSx and Admin contract addresses for your target chain.

| Variable              | Use                                                                       |
| --------------------- | ------------------------------------------------------------------------- |
| `CHAIN_NAME`          | RPC URL or alias passed to `vm.createSelectFork`                          |
| `PLUGIN_REPO_FACTORY` | Existing OSx plugin-repository factory                                    |
| `DAO_FACTORY`         | Existing OSx DAO factory                                                  |
| `ADMIN_REPO`          | Existing Admin plugin repository; the script selects release 1, build 2   |
| `ADMIN_OWNER`         | Initial owner of the installed Admin plugin                               |
| `PLUGIN_MAINTAINER`   | Maintainer of the new Capital Distributor plugin repository               |
| `PLUGIN_NAME`         | Optional repository subdomain; defaults to a timestamp-based name         |
| `DAO_NAME`, `DAO_URI` | Optional DAO subdomain and URI; defaults are generated from the timestamp |
| `FEE_RECIPIENT`       | Optional strategy fee recipient; defaults to zero                         |
| `FEE_BASIS_POINTS`    | Optional fee rate; defaults to zero, maximum 1,000 (10%)                  |

Set a nonzero recipient if you charge a fee. Keep signing credentials out of committed configuration.

Set `CHAIN_NAME` to the same network as `--rpc-url`. The script uses `CHAIN_NAME` to select the fork. The `mainnet` and `sepolia` aliases in [foundry.toml](./foundry.toml) require `API_KEY_ALCHEMY`. Source verification uses `API_KEY_ETHERSCAN`.

## Simulate before broadcasting

Create the deployment directory. Export variables used in shell arguments so the shell can expand them. Foundry reads the remaining inputs from `.env`.

```sh
mkdir -p deployments
export CHAIN_NAME=sepolia
export DEPLOYER_ADDRESS=0xYourDeployerAddress
forge script script/Deploy.s.sol:Deploy \
  --rpc-url "$CHAIN_NAME" \
  --sender "$DEPLOYER_ADDRESS" \
  -vvv
```

Use the address of the account that will broadcast. Check that the simulation publishes the repository and installs both plugins on the intended network.

The script deploys the two registries, registers the Merkle strategy and vault encoder, publishes release 1/build 1 and creates the DAO. It writes `deployments/deployment-<chainId>-<timestamp>.json` on every run. Simulation addresses are predictions. Confirm deployed addresses from the transaction receipts.

For VE payouts, [register the VE lock encoder](https://github.com/aragon/protocol-doc/blob/main/guides/distribute-ve-locks.md#1-register-the-encoder) separately.

To broadcast the same reviewed configuration with an account stored in a Foundry keystore:

```sh
forge script script/Deploy.s.sol:Deploy \
  --rpc-url "$CHAIN_NAME" \
  --account deployer \
  --broadcast \
  -vvv
```

Replace `deployer` with your keystore account name. The Makefile targets `deploy-dry` and `deploy` use `CHAIN_NAME` and pass `PRIVATE_KEY` on the command line.

## Install into an existing DAO

Get the [installation data and permissions](https://github.com/aragon/protocol-doc/blob/main/plugins/capital-distributor/setup.md#installation), then follow the [OSx installation flow](https://github.com/aragon/protocol-doc/blob/main/guides/install-a-plugin.md). Once installed, [authorize payouts and create a campaign](https://github.com/aragon/protocol-doc/blob/main/guides/distribute-tokens.md).

## Confirm the deployment

Record the chain, source commit, deployment transactions, DAO, plugin proxy and implementation, setup, factories and execution helper. Compare permissions with the [setup reference](https://github.com/aragon/protocol-doc/blob/main/plugins/capital-distributor/setup.md#installation) and confirm who controls the DAO.

Check each [factory registration](https://github.com/aragon/protocol-doc/blob/main/plugins/capital-distributor/setup.md#strategy-and-encoder-registries) for the expected implementation and fee terms.

Simulate a claim with the intended token, proof and fees. Verify each [authorized call](https://github.com/aragon/protocol-doc/blob/main/plugins/capital-distributor/payouts.md), including the approval and deposit for a vault or VE payout.

Tests for these paths are in [the plugin tests](./tests/CapitalDistributorPluginTest.t.sol),
[execution-condition tests](./tests/integration/ExecuteConditionIntegrationTest.t.sol), and
[vault encoder tests](./tests/payoutActionEncoders/VaultDepositPayoutActionEncoderTest.t.sol).
