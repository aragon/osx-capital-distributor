# Capital Distributor [![Github Actions][gha-badge]][gha] [![Foundry][foundry-badge]][foundry] [![License: AGPL v3][license-badge]][license]

[gha]: https://github.com/aragon/osx-capital-distributor/actions
[gha-badge]: https://github.com/aragon/osx-capital-distributor/actions/workflows/ci.yml/badge.svg
[foundry]: https://getfoundry.sh/
[foundry-badge]: https://img.shields.io/badge/Built%20with-Foundry-FFDB1C.svg
[license]: https://www.gnu.org/licenses/agpl-3.0
[license-badge]: https://img.shields.io/badge/License-AGPL%20v3-blue.svg

Capital Distributor is an Aragon OSx plugin for airdrops, grants and rewards. A DAO publishes a Merkle root with each
recipient’s allocation. Recipients submit a proof to claim their share from the DAO treasury. For recurring rewards, the
DAO can update the root with cumulative amounts. The plugin deducts previous claims and any campaign fee before paying
the recipient.

For new automated capital flows, we recommend [Capital Tree](https://github.com/aragon/capital-tree). Choose Capital
Distributor when you need a campaign with a claim window, batched claims or a payout that creates vault shares or a
voting escrow position.

## Supported payouts

The DAO chooses one payout method per campaign.

| Use case                                 | What the recipient receives                  | Implementation                                                                        |
| ---------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------- |
| Pay an airdrop, grant or reward directly | ERC-20 tokens                                | [Direct transfer](src/CapitalDistributorPlugin.sol)                                   |
| Deposit a reward into a vault            | Vault shares minted to the recipient         | [Vault deposit encoder](src/payoutActionEncoders/VaultDepositPayoutActionEncoder.sol) |
| Lock a reward in voting escrow           | A new position NFT for each successful claim | [VE lock encoder](src/payoutActionEncoders/VotingEscrowLockPayoutActionEncoder.sol)   |

The deployment script registers the vault encoder. For VE payouts, register the lock encoder with the
[action encoder factory](src/factories/ActionEncoderFactory.sol) and authorize the DAO to approve and deposit the payout
token.

## Client examples

| Project                                                                                                 | Use case                                                                              |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Boundless](https://blog.aragon.org/introducing-the-capital-distributor-automating-onchain-incentives/) | Used Merkle proofs to distribute its airdrop.                                         |
| [Cryptex](https://github.com/aragon/app/pull/1028)                                                      | The Aragon app uses Cryptex’s rewards API to prepare token distributions for its DAO. |
| [Katana](https://github.com/aragon/app/pull/996)                                                        | The Aragon app calculated Katana reward allocations during campaign creation.         |

## Technical stack and source

The contracts use Solidity 0.8.29, the Aragon OSx plugin framework, and OpenZeppelin 4.9.6. The plugin uses UUPS
upgrades authorized through the DAO. Foundry builds and tests the contracts; Bun installs Solidity dependencies into
`node_modules` from the checked-in lockfile.

| Component                                 | Source                                                                             |
| ----------------------------------------- | ---------------------------------------------------------------------------------- |
| Campaign and claim execution              | [CapitalDistributorPlugin](src/CapitalDistributorPlugin.sol)                       |
| Merkle allocation strategy                | [MerkleDistributorStrategy](src/allocatorStrategies/MerkleDistributorStrategy.sol) |
| Implementation registration and instances | [Factories](src/factories/)                                                        |
| Installation and permissions              | [CapitalDistributorPluginSetup](src/CapitalDistributorPluginSetup.sol)             |

## Local development

Install [Foundry v1.3.0](https://getfoundry.sh/) to match CI, [Bun](https://bun.sh/), and Git.

```sh
git clone https://github.com/aragon/osx-capital-distributor.git
cd osx-capital-distributor
bun install --frozen-lockfile
forge build
forge test
```

| Command                   | Purpose                                           |
| ------------------------- | ------------------------------------------------- |
| `bun run lint`            | Check Solidity formatting and Prettier formatting |
| `forge test -vvv`         | Run tests with detailed failure output            |
| `forge coverage`          | Generate a coverage summary                       |
| `forge test --gas-report` | Report gas used by tested calls                   |

The [CI workflow](.github/workflows/ci.yml) uses the `ci` profile, which raises fuzz runs from 1,000 to 10,000.

## Guides and source

[Protocol docs](https://github.com/aragon/protocol-doc/blob/main/plugins/capital-distributor.md) cover campaign setup,
permissions and claims.

| Goal                                                 | Read                                                                                                                                     |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Create campaigns, serve proofs, and integrate claims | [Campaign walkthrough](https://github.com/aragon/protocol-doc/blob/main/guides/distribute-tokens.md)                                     |
| Deploy and verify Capital Distributor                | [Deployment guide](./DEPLOYMENT.md)                                                                                                      |
| Generate Merkle roots and proof files                | [Merkle tools](https://github.com/aragon/protocol-doc/blob/main/tooling/capital-distributor-merkle.md)                                   |
| Look up campaign structs and external methods        | [Plugin interface](src/interfaces/ICapitalDistributorPlugin.sol)                                                                         |
| Extend allocation or payout behavior                 | [Strategy base](src/allocatorStrategies/AllocatorStrategyBase.sol), [encoder base](src/payoutActionEncoders/PayoutActionEncoderBase.sol) |
| Review tests                                         | [Test directory](tests/)                                                                                                                 |
| Review audit material                                | [Audit directory](audits/)                                                                                                               |

Audit reports are stored in [`audits/`](audits/); each report identifies its covered revision and scope.

## License

[GNU Affero General Public License v3.0 or later](LICENSE.md).
