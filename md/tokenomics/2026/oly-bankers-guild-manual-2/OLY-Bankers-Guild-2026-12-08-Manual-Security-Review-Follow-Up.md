# Bankers Guild

> Follow-up review of OLY allocation, auctions, and payouts on Robinhood Chain

**Audita · Final security audit · December 8, 2026**

## Review details

- **Audit period:** December 1, 2026 to December 5, 2026
- **Remediation period:** December 7, 2026 to December 8, 2026
- **Audited commit:** `19ecefa0392f966ad84054178dab9598ed8cb99e`
- **Remediation commit:** `6c1208183040fca769d6e73234a9a2e94b3da573`
- **Additional review commit:** `c6d42118c242f5481e35191a69a4051726a3ebab`
- **Findings:** 1 medium · 2 low · 3 informational

## Scope

- `src/OLYAuction.sol`
- `src/interfaces/IOLYAuction.sol`
- `src/interfaces/external/IArbBridge.sol`
- `src/robinhood/interfaces/IPriceProvider.sol`
- `src/robinhood/guild/GuildEthRouter.sol`
- `src/robinhood/guild/GuildPayouts.sol`
- `src/robinhood/guild/GuildRewardSplitter.sol`
- `src/robinhood/guild/GuildUpgradeable.sol`
- `src/robinhood/guild/BranchAuction.sol`
- `src/robinhood/guild/GuildSeatAuction.sol`
- `src/robinhood/guild/GuildMint.sol`
- `src/robinhood/guild/DiscountWindow.sol`
- `src/robinhood/guild/OLYGuild.sol`
- `src/robinhood/guild/interfaces/IOLYGuild.sol`
- `src/robinhood/guild/libs/GuildMath.sol`
- `script/robinhood/DeployGuild.s.sol`
- `script/ethereum/UpgradeOLYAuctionGuildBridge.s.sol`
- `script/ethereum/UpgradeFarmKeeperTickRangeMigration.s.sol`
- `script/export-abis.mjs`

The scope covers 15 Solidity source files and four deployment and maintenance scripts. The remediation commit contains all seven reviewed merges into feat/oly-bank-v2.

### Contracts reviewed

- `src/robinhood/guild/OLYGuild.sol`: Tracks soulbound Seats and OLY ledger balances, and releases OLY when members retire branches.
- `src/robinhood/guild/GuildMint.sol`: Runs the whitelist and public founding sale and handles owner-authorized airdrops.
- `src/robinhood/guild/GuildSeatAuction.sol`: Sells post-founding Seats for ETH through a Dutch auction.
- `src/robinhood/guild/BranchAuction.sol`: Sells branch expansions for ETH through recurring Dutch auction sessions.
- `src/robinhood/guild/DiscountWindow.sol`: Sells OLY lots for ETH and credits purchases to each Seat’s ledger.
- `src/robinhood/guild/GuildEthRouter.sol`: Routes sale ETH to the vault, Buy & Burn and the genesis wallet.
- `src/robinhood/guild/GuildPayouts.sol`: Tracks member payout eligibility and records claims across reward cycles.
- `src/robinhood/guild/GuildRewardSplitter.sol`: Splits vault harvests between the member and staker payout ledgers.
- `src/OLYAuction.sol`: Bridges OLY to the Guild and Discount Window, then burns unreserved OLY at retirement.

### Privileged roles

- **Guild owner:** The configured deployment owner controls Guild module wiring, sale configuration, auction activation, the Discount Window pause and upgrades.
- **Ethereum auction owner:** The OLYAuction proxy owner controls recipient setup, bridge transfers, retirement and upgrades.
- **Ethereum FarmKeeper owner:** The FarmKeeper owner authorizes upgrades and tick-range migration on Ethereum.
- **Genesis wallet:** The address configured in GuildEthRouter withdraws its share of sale proceeds and can transfer the role.

---

## Project summary

Users pay ETH for Guild Seats, branches, and discounted OLY on Robinhood Chain. Members retire branches to withdraw the OLY credited to their Seats after a resolution fee.

The Ethereum auction funds the Guild with 300 million OLY for issuance and 100 million OLY for discount sales. The Guild allocates issuance to active branches and credits discount purchases to Seats. The ETH router distributes sale proceeds, and the reward splitter shares vault harvests between members and stakers.

The follow-up review covered PR #227, which lets the owner start issuance after distributing founding Seats by airdrop without a sale. The review confirmed fixes for post-launch mint configuration, reentrancy during issuance startup, and outdated founding Seat figures in the documentation and simulations.

### Posture: before

#### Bridge upgrade and refunds | L-01 · I-01

The bridge upgrade introduced new state and a retryable ticket refund path. The findings cover the storage reserved for future upgrades and the address that receives unspent ETH.

#### Reward splitter accounting | I-02 · I-03 · L-02

Ledger callbacks and changes in token balances can make a parked share differ from the amount available to deliver. The findings cover gas handling, when the splitter reads pending balances, and how it allocates a loss.

#### Exit fee calculation | M-01

The reviewed system measured exit pressure by the number of branches retired. The finding concerns how that measure treats a Seat with a large OLY balance.

### Posture: after

**5 of 6 findings fixed and verified.** The reviewed changes specify the bridge refund address, preserve the auction storage layout, correct two splitter delivery paths, and measure exit pressure in OLY.

The splitter now writes down parked shares when it detects a shortfall. A loss covered by new revenue before distribution can still go unobserved, which the team acknowledged. The Guild and splitter compiled from the same Git tree as the merged remediation commit. The auction fixes were reviewed in source because the full build could not resolve the Universal Router dependency.

## Findings

### M-01 | Medium | Fixed | Exit pressure counts retired branches and ignores the OLY released

*Source issue #5*

#### Description

`retireBranch` prices the resolution fee from the number of branches retired in the last 7 days. It records each retirement as one unit before it reads the amount that leaves:

```solidity
uint256 feeWad = _feeWad();
uint256 feeBps = GuildMath.toBpsUp(feeWad);
if (feeBps > maxFeeBps) revert OLYGuild__FeeAboveMax(feeBps, maxFeeBps);
_recordRetired();

_settle(c);
uint256 amount = c.ledger / n;
```

`_recordRetired` adds 1 for each retired branch, and `GuildMath.resolutionFeeWad` raises the fee with the share of branches retired, up to the 60% ceiling when a tenth of the Guild retires in the window. The OLY that a retirement releases never enters the fee. Two cases follow.

A branch on a Seat with an empty ledger pays no fee and still counts. An attacker who buys branches at the 0.05 ETH floor and retires them empty pushes the fee for every other exit to the ceiling. The NatSpec on `_feeWad` states that "every exit pays for its own pressure rather than leaving the cost to whoever exits next". That does not hold for these retirements.

A large ledger on one branch leaves at the base fee. `DiscountWindow` credits up to 5 lots per window to an NFT whatever its branch count, so one branch can hold a large ledger. That branch counts as one retirement, while the same OLY spread over many branches pays the surcharge.

#### Impact

Any holder of cheap branches can hold every other exit at the 60% fee for 7 days, and can repeat this each week. With a lower `maxFeeBps` the exit reverts, so a member waits or accepts the fee. The attacker gains only a pro rata share of the redistributed half of those fees, through the branches it keeps.

The surcharge also does not respond to the size of an exit, so the largest ledgers leave at the base fee.

#### Recommendation

Record the OLY that each retirement releases, and measure exit pressure as the OLY released in the window against the OLY held in ledgers. This covers both cases.

Alternatively, skip `_recordRetired` when `amount` is below a minimum. This stops the empty-branch case only:

```solidity
_settle(c);
uint256 amount = c.ledger / n;
if (amount >= MIN_PRESSURE_AMOUNT) _recordRetired();
```

If pressure by branch count is the intended design, correct the NatSpec on `_feeWad` to say so.

#### Team

The fee uses the quantity of OLY retired from the ledger and the outstanding OLY balance to measure pressure. The fee quote now takes a Seat ID so it represents that Seat’s exit size. The integrated Guild compiled with Solidity 0.8.30.

PR #228 · Patch b35debe · Merge 6c12081

### L-01 | Low | Fixed | `bridgeToGuild` refunds unspent ticket ETH to an aliased address when the owner is a contract

*Source issue #1*

#### `bridgeToGuild` refunds unspent ticket ETH to an aliased address when the owner is a contract

#### Description

`bridgeToGuild` passes `msg.sender`, the owner, as `_refundTo` to the gateway router in OLYAuction.sol#L331-L333:

```solidity
RH_GATEWAY_ROUTER.outboundTransferCustomRefund{value: msg.value}(
    address(oly), msg.sender, to, amount, maxGas, gasPriceBid, abi.encode(maxSubmissionCost, bytes(""))
);
```

The gateway hands this address to the Inbox as the excess fee refund address, and the Inbox replaces a refund address that has code with its L1-to-L2 alias. `OLYAuction` is on the list of contracts that `MigrateOwnershipToTimelock` hands to a timelock (MigrateOwnershipToTimelock.s.sol#L48). If that migration runs before the bridge, the unspent submission cost and gas go to the timelock's alias on Robinhood Chain. The NatSpec states that the refund goes "to the caller on Robinhood Chain", which does not hold in that case.

The deployed Inbox version and the current owner type were not checked on-chain.

#### Impact

With the values in `UpgradeOLYAuctionGuildBridge` (300,000 gas at a bid of at least 20 gwei, a deposit under 100,000 gas, and a submission cost at 3x or 10x the fee), each ticket refunds about 0.004 to 0.006 ETH. The timelock can recover it only by sending its own L1-to-L2 message through a proposal. No funds leave protocol control.

#### Recommendation

Take the Robinhood Chain refund address as a parameter of `bridgeToGuild` and pass it as `_refundTo`, so the owner names an address it controls there. Alternatively, run both bridges while the owner is still an EOA and correct the NatSpec to describe the aliasing.

#### Team

The owner selects the Robinhood Chain refund recipient explicitly. The bridge call passes it through the custom-refund gateway entry point and checks that it is nonzero and has no code on Ethereum. The reviewed source contains the matching script and contract interfaces.

PR #221 · Patch 952a29f · Merge 323e177

### L-02 | Low | Partly fixed | A loss on a parked splitter share is repaid from both legs later revenue

*Source issue #6*

#### Description

`GuildRewardSplitter` counts only the balance above `totalPending` as new revenue, and `_deliver` sends a leg's whole `pending` amount or nothing, starting with the staker leg (GuildRewardSplitter.sol#L82-L98):

```solidity
uint256 held = totalPending[t];
uint256 fresh = bal > held ? bal - held : 0;
...
_deliver(stakerPayouts, t, one);
_deliver(guildPayouts, t, one);
```

Nothing books a balance drop against the parked shares. If the balance falls below `totalPending`, later inflows first fill the gap, so both legs repay a loss that hit one leg's parked share. This breaks the rule in the `_deliver` NatSpec that later revenue never repays an earlier loss. When both legs are parked, the staker leg is paid in full and the member leg carries the whole loss.

Robinhood Stock tokens can cause the drop: they expose role-gated `adminBurn(address,uint256)` from any holder, and a blocked ledger parks a leg. For example, with the staker leg parked, a burn of 40 from a split of 100 followed by 100 of new revenue pays each leg 80, where members should get 100 and stakers 60.

#### Impact

An issuer burn from the splitter moves part of a parked leg's loss to the other leg's later revenue. A parked leg grows with every harvest, so the share at risk can be large. Only the token's role holder can trigger it, and nobody gains. No funds leave protocol control.

#### Recommendation

When `bal < totalPending[t]`, scale each `pending[ledger][t]` by `bal / totalPending[t]` and set `totalPending[t] = bal` before delivering, so the loss stays on the parked shares and later inflows count as new revenue.

#### Team

The splitter writes down parked shares when it observes a balance below total pending. Fresh revenue that covers a burn before distribution can still hide that loss from the splitter. The report retains the auditor’s Partly fixed status and the client’s acknowledgment of the residual behavior.

PR #225 · Patch 23f5297 · PR #226 · Patch e45fe26 · Patch 7c71b10 · Merge c9e7913 · Merge 8985123

### I-01 | Informational | Fixed | `OLYAuction` storage gap shrinks by one slot more than the new variables use

*Source issue #2*

#### Description

The upgrade adds five state variables and reduces `__gap` from 50 to 45 slots in OLYAuction.sol#L83-L95:

```solidity
uint256 public bridgedToGuild;
bool public retired;
address public guildRecipient;
address public windowRecipient;
mapping(address recipient => uint256 amount) public bridgedTo;

uint256[45] private __gap;
```

`retired` and `guildRecipient` share slot 11, so the new variables use four slots, not five. `forge inspect` places `__gap` at slots 14 to 58, while the layout before the upgrade ended at slot 59. Total storage is one slot shorter after the upgrade.

#### Impact

No variable follows the gap, so nothing collides today. A later upgrade that sizes its changes against the original 50-slot reservation would be off by one slot.

#### Recommendation

Set the gap to `uint256[46]`, so the layout ends at slot 59 as before.

#### Team

The bridge fields use four slots because the retired flag and Guild recipient pack together. The patch restores the storage gap to 46 slots so the reserved layout ends at slot 59. This was checked against the merged declarations and the PR storage-layout record.

PR #222 · Patch fc69bdd · Merge 1210c3e

### I-02 | Informational | Fixed | `GuildRewardSplitter` out-of-gas check misses a failure one proxy deep

*Source issue #3*

#### Description

`_trySync` and `_deliver` treat a failed call as out of gas only when 1/64 of the gas or less remains (GuildRewardSplitter.sol#L116, GuildRewardSplitter.sol#L125-L133):

```solidity
function _trySync(address ledger, address[] memory tokens) internal returns (bool ok) {
    uint256 gasBefore = gasleft();
    try ISyncablePayouts(ledger).sync(tokens) {
        ok = true;
    } catch {
        if (gasleft() <= gasBefore / 64) revert GuildRewardSplitter__InsufficientGas();
        emit SyncFailed(ledger);
    }
}
```

Both ledgers are ERC1967 proxies. When the implementation runs out of gas, the proxy returns the 1/64 it kept, so the splitter has about 2/64 left and takes the failure for a normal one. `GuildEthRouter` uses `OUT_OF_GAS_DIVISOR = 8` for this reason (GuildEthRouter.sol#L36-L39).

Only the last leg of a token, the member ledger, is affected. A nested failure on the staker leg leaves too little gas for the member leg, and the whole call reverts. With `GuildPayouts` and a simple staker ledger, one ERC-20 split costs about 371,000 gas, below `SPLIT_GAS` of 500,000, so the case cannot be reached today.

`test_poc_nestedOutOfGasSync_isParkedNotReverted` places a gas-hungry ledger behind an ERC1967 proxy as the member ledger. `distribute` with 700,000 gas succeeds and parks the member share. `test_poc_bareOutOfGasSync_reverts` shows that the same ledger without the proxy reverts:

```
[PASS] test_poc_bareOutOfGasSync_reverts()
[PASS] test_poc_gasOfOneTokenSplit()
  gas for one ERC20 split: 371467
[PASS] test_poc_nestedOutOfGasSync_isParkedNotReverted()
```

#### Impact

If a ledger upgrade or a costly payout token pushes one token's split above `SPLIT_GAS`, a caller who picks the gas limit can make the member ledger's sync or transfer fail. The share then waits in `pending`, or arrives without a sync, until a later call. Any caller can retry. No funds leave protocol control.

#### Recommendation

Use the same divisor as `GuildEthRouter` in both checks:

```solidity
if (gasleft() <= gasBefore / 8) revert GuildRewardSplitter__InsufficientGas();
```

#### Team

The splitter now uses the larger remaining-gas threshold for both ledger sync and transfer failures. The change addresses the one-proxy failure path described in the issue. The integrated splitter compiled with Solidity 0.8.30.

PR #223 · Patch 1894699 · Merge 5f0b949

### I-03 | Informational | Fixed | `GuildRewardSplitter._deliver` reads the pending share before the ledger sync

*Source issue #4*

#### Description

`_deliver` reads `pending[ledger][t]` and then calls `_trySync`, an external call, before it clears the share (GuildRewardSplitter.sol#L105-L110):

```solidity
uint256 amount = pending[ledger][t];
if (amount == 0 || !_trySync(ledger, one)) return;
// Cleared before the transfer, so a `distribute` from inside it can't deliver it twice.
pending[ledger][t] = 0;
totalPending[t] -= amount;
```

`distribute` and `sync` have no reentrancy guard. A ledger that calls `distribute` from inside its sync receives its share in the inner call. The outer call then subtracts `amount` from `totalPending` again and sends it a second time, drawn from the other ledger's parked share.

`test_poc_reentrantSync_paysStakerTwice` parks the member share, adds 10 ETH of new revenue, and lets the staker ledger reenter once:

```
staker balance (fair: 10 ether): 15000000000000000000
member pending  (fair: 10 ether): 10000000000000000000
splitter balance: 5000000000000000000
```

Neither ledger can reenter today. Both make only static calls during sync, and the ledgers are fixed at initialization.

#### Impact

None with the current ledgers. If an upgrade of `GuildPayouts` adds an outgoing call to `sync`, one ledger could take the other's parked share, leaving `pending` larger than the splitter's balance.

#### Recommendation

Read `amount` after `_trySync` returns:

```solidity
if (pending[ledger][t] == 0 || !_trySync(ledger, one)) return;
uint256 amount = pending[ledger][t];
if (amount == 0) return;
```

Alternatively, add a reentrancy guard to `distribute` and `sync`.

#### Team

The delivery path reads the pending amount after ledger sync returns, so it uses the latest recorded share before transferring. The integrated splitter compiled with Solidity 0.8.30.

PR #224 · Patch 23d7ccd · Merge a0f9103

### Additional review

*Source issue #7*

#### PR #227 review and issues to fix


#### 1. [Low] Lock `GuildMint.setSchedule()` and `setMerkleRoot()` once epoch one has started

**Files:** `GuildMint.sol` (`setSchedule`, L100-L110) · `GuildMint.sol` (`setMerkleRoot`, L114-L119)

**Issue:**  
Previously, epoch one could only be triggered after a sale opened (`whitelistStart != 0 && block.timestamp >= whitelistStart`), which naturally locked `setSchedule`. With the new airdrop-only launch, `whitelistStart` stays `0` permanently after `guild.startIssuance()` closes founding distribution. As a result, `owner` can still call `setSchedule()` and `setMerkleRoot()` after epoch one, mutating `whitelistStart`, `publicStart`, and `merkleRoot` and emitting `ScheduleSet` / `MerkleRootSet`.

While no extra seats can be minted (`mintWhitelist`, `mintPublic`, `publicMintOpen`, `remaining`, and `OLYGuild.mintNft` all guard on `issuanceStarted()` / `epochOne != 0`), allowing schedule mutation post-epoch one pollutes on-chain state and can confuse indexers (`olympusx-ponder#2`) and frontends.

**Fix:**  
Guard both functions when issuance has already started, and add a unit test in `GuildLaunchRules.t.sol` asserting both revert after `startIssuance()`:

```solidity
function setSchedule(uint64 _whitelistStart, uint64 _publicStart, bytes32 _merkleRoot) external onlyOwner {
    if (guild.issuanceStarted() || (whitelistStart != 0 && block.timestamp >= whitelistStart)) {
        revert GuildMint__AlreadyOpen();
    }
    ...
}

function setMerkleRoot(bytes32 _merkleRoot) external onlyOwner {
    if (rootLocked || guild.issuanceStarted()) revert GuildMint__RootLocked();
    ...
}
```

---

#### 2. [Low] Add `nonReentrant` to `OLYGuild.startIssuance()`

**Files:** `OLYGuild.sol` (`startIssuance`, L241-L260) · `OLYGuild.sol` (`mintNft`, L266-L295)

**Issue:**  
`mintNft()` increments `lastNftId` (L284) before calling `_safeMint(to, nftId)` (L290, triggering `onERC721Received`) and `_notifyPayouts(nftId, 1)` (L294). Because `startIssuance()` does not have `nonReentrant`, if the 300M OLY budget is already funded before the final airdrop batch completes, a contract receiving Seat `#2,000` can re-enter `guild.startIssuance()` inside `onERC721Received` before `mintNft()` finishes.

No extra OLY can be extracted today (`epochOne == lastAccrual == block.timestamp` and 1-branch Seats don't affect payout checkpoints), but closing cross-function reentrancy into `startIssuance()` is cleaner and future-proof.

**Fix:**
```solidity
function startIssuance() external nonReentrant {
```

---

#### 3. [Docs & Tests] Update stale `1,000` founding-branch references

- `test/robinhood/guild/GuildEconomicSims.t.sol`:
  - `test_sim_discountFlip()` (L54-L59) comment still references `1,000 founding branches` (0.1% pressure), while `_sellOutFounding()` now mints `2,000`.
  - `test_sim_fixedFloorsAgainstOlyPrice()` (L253-L261) comment and `console2.log` header still print `(1,000 branches, epoch one)` while computing values for `2,000` branches (~41 days per branch floor instead of ~21).
- `OLYGuild-Economic-Review.md` (Sections 2 and 5): still reports 1,000-branch numbers (~21 days) instead of 2,000 branches (~41 days), out of sync with the updated `OLYGuild-Whitepaper.md`.
- `script/robinhood/DeployGuild.s.sol` (L130-L132): comment still says `pick the founding sale's opening before deploying` right above the updated `require` string (`founding opening + 2 days`).

#### Team

1. **Fixed.** The schedule and Merkle root setters stop accepting changes once issuance starts. The reviewer confirmed the three fixes in issue #7 on PR #227. `9eef48fbf483f5fe12a2019a4fd7eea40bca23b7`
2. **Fixed.** The issuance entry point applies the reentrancy guard. `d4ec46e4e06dcb41470231a4c3c865ac17c0eced`
3. **Fixed.** The economic documentation, simulation references, and deployment comment reflect the airdrop launch and 2,000 founding branches. `4651c1292b3dadb9a2fd7f6803018e6d44d15e5a`
