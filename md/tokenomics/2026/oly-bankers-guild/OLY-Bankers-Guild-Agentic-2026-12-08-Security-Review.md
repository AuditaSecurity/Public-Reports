# Bankers Guild

> OLY allocation, Seat auctions, and payouts on Robinhood Chain

**Audita · Agentic AI final review · December 8, 2026**

## Review details

- **Audit period:** November 20, 2026 to November 27, 2026
- **Remediation period:** November 29, 2026 to November 30, 2026
- **Audited commit:** `5a3076cd64fc140cafcc928c16093bd62652daf7`
- **Remediation commit:** `e460d05a43d5d76b50fb2a4edad293dd729ff23a`
- **Findings:** 20 low · 51 informational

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

The scope covers 15 Solidity source files and four deployment and maintenance scripts.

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

On Robinhood Chain, users pay ETH for Guild Seats, additional branches, and discounted OLY. Members retire branches to withdraw the OLY credited to their Seats after a resolution fee.

The Ethereum auction contract funds the Guild with 300 million OLY for issuance and 100 million OLY for the discount window. On Robinhood Chain, the Guild allocates the issuance budget to active branches and credits discount purchases to the buyer’s Seat. Payout cycles use branch holdings to determine eligibility.

The ETH router splits sale proceeds among the vault, Buy & Burn, and the genesis wallet. The reward splitter divides vault harvests between the member and staker payout ledgers.

### Posture: before

#### Sale timing and auction settlement | L-01 · L-02 · L-03 · I-03 · I-04 · L-06 · L-08 · I-13 · I-14 · I-15 · I-16 · I-17 · I-18 · I-19 · I-22 · L-09 · I-27 · L-16 · I-29 · I-33 · I-34 · I-35 · I-45 · I-51

Sale and round transitions can leave published prices, allocations, and claim data out of step with contract state. Several findings concern the conditions for launching, pausing, closing, or restarting a sale.

#### Payout accounting and rewards | L-04 · I-01 · I-02 · I-20 · L-15 · L-19 · L-20 · I-28 · I-36 · I-37 · I-46 · I-47 · I-50

Rounding, unbooked losses, and changes to token balances or destinations can change which cohort receives value. Findings also cover where sale ETH enters the payout path and how members receive rewards.

#### Routing and privileged configuration | L-05 · I-07 · I-08 · I-09 · I-10 · L-07 · I-12 · L-13 · L-14 · I-38 · I-42 · I-43 · I-44 · I-48 · I-49

The Guild relies on correctly wired modules and destinations that can accept transfers. Incorrect configuration or a failed destination can disrupt sales or delay funds, and upgrade authority determines what the owner can recover.

#### Bridge and deployment checks | I-05 · I-06 · I-11 · I-21 · I-23 · I-24 · I-25 · I-26 · L-10 · L-11 · L-12 · L-17 · L-18 · I-30 · I-31 · I-32 · I-39 · I-40 · I-41

The deployment, bridge, and migration paths rely on assumptions about addresses, balances, fees, and live chain state. Missing checks or incomplete reporting can let a misconfiguration persist until a later call fails.

### Posture: after

**26 of 71 findings fixed and verified.** The agentic follow-up compared merged patches with the findings and checked the pinned source. Changes cover the Discount Window clock and inventory checks, Guild module wiring, payout accounting, and deployment and bridge checks.

Four findings were partly fixed. The remaining gaps concern gas handling, ticket reporting, deployment address checks, and Buy & Burn V2 validation. Four findings remain open, and the team documented its acceptance of 37 others.

## Findings

### L-01 | Low | Fixed | Pausing the discount window does not stop its price decay or its 24-hour clock

*Source issue #1*

#### Affected code

* `src/robinhood/guild/DiscountWindow.sol`, setPaused(), currentLotPrice(), isOpen(), openWindow(), buy()
* `OLYGuild-Whitepaper.md`, lines 350-351

#### Description

`DiscountWindow.setPaused` only sets a flag. While the window is paused, `buy` reverts, but the price and the closing time (`isOpen`) still run from `windowStart`:

```solidity
function currentLotPrice() public view returns (uint256) {
    return GuildMath.halvingDecay(windowStartPrice, floorPrice, block.timestamp - windowStart, HALF_LIFE);
}
```

The paused hours therefore count as hours in which nobody wanted to buy. The whitepaper describes a pause as neutral: "Pausing sells nothing, moves no OLY and can't redirect the stock." (`OLYGuild-Whitepaper.md:350-351`). It says the calendar of windows keeps running, but not that a pause lowers the price of an open window.

A pause has two effects:
- **Unpause inside the window.** Buyers come back to a lower price. With the 0.36 ETH launch opening and the 0.12 ETH floor, a 9-hour pause that starts one hour in drops the lot price from about 0.32 ETH to about 0.16 ETH.
- **Pause until the window closes.** If nothing sold before the pause, `openWindow` treats the window as one that sold nothing, so the next window opens near the floor.

#### Impact

The router, and the vault, Buy & Burn and genesis legs behind it, receive less ETH for the same OLY. In the 9-hour case the 40 lots of one window sell for about 6.5 ETH instead of the 12.9 ETH they cost when the pause began. This needs the owner to pause while a window is open, but that is the documented emergency use of the pause, and the owner cannot restore the window's clock.

#### Recommendation

On unpause, move `windowStart` forward by the time the window spent paused, so neither the price nor the close counts the pause.


#### Fix review

The paused window keeps its price and remaining sale time. Unpausing extends only an active window with lots left, covering the sold-out case raised in follow-up. Assessed against the merged change and the pinned remediation source.

PR #194 · Patch 404e85e · Patch 8ea3b81 · Merge f62b0d2

### L-02 | Low | Fixed | Opening-price setters have no upper bound, so a wrong opening can freeze the auctions

*Source issue #2*

#### Affected code

* `src/robinhood/guild/libs/GuildMath.sol`, halvingDecay()
* `src/robinhood/guild/BranchAuction.sol`, activate(), _rollSession()
* `src/robinhood/guild/GuildSeatAuction.sol`, activate()
* `src/robinhood/guild/DiscountWindow.sol`, scheduleFirstWindow(), openWindow()

#### Description

`BranchAuction.activate`, `GuildSeatAuction.activate` and `DiscountWindow.scheduleFirstWindow` check the opening price only from below. None of them can be changed once its auction has started, so only an upgrade can correct a wrong value.

An opening that is far too high does not simply decay back to a normal price:

- **Overflow.** `GuildMath.halvingDecay` multiplies the gap to the floor by a factor scaled by 1e18:
  ```solidity
  return floor + (gap * exp2Neg((elapsed * WAD) / halfLife)) / WAD;
  ```
  The product overflows when the gap is above about 1.16e59 wei. With an opening of `type(uint256).max`, every price call reverts. The branch auction and the discount window then never sell again, and the Seat auction recovers only after about 239 hours.
- **Restart rules.** Large openings that do not overflow also stall sales. A discount opening of 0.36 ETH scaled by 1e18 a second time (3.6e35 wei) needs ten unsold windows, 280 days, to fall back to 0.36 ETH, because `openWindow` passes 1/64 of an unsold window's gap to the next window. A branch opening of 10,000 ETH that does not sell on the first day never falls below about 156 ETH afterwards, because `_rollSession` restarts every unsold session at the opening.

#### Impact

With an opening of `type(uint256).max`, the branch auction is blocked until an upgrade, so no Seat can grow past one branch, and the discount window's 100,000,000 OLY stock cannot be sold. With the mis-scaled opening, the discount window needs 280 days of unsold windows to return to its intended price. No user funds are taken. This needs the trusted owner to pass a wrong opening price, such as a "no cap" maximum or a value scaled twice.

#### Recommendation

In `BranchAuction.activate`, `GuildSeatAuction.activate` and `DiscountWindow.scheduleFirstWindow`, reject an opening price above 1,000 times `floorPrice`.


#### Fix review

The three opening setters cap prices at 1,000 times their floors. The branch change also relies on PR #168 for preserving the opening through unsold sessions. Assessed against the merged change and the pinned remediation source.

PR #195 · Patch 5f6897c · Merge 75cc86b · PR #168 · Patch 79c87fb · Merge 69d5fdf

### L-03 | Low | Fixed | First discount window can open on one donated lot before the bridged stock lands

*Source issue #3*

#### Affected code

* `src/robinhood/guild/DiscountWindow.sol`, openWindow(), scheduleFirstWindow(), buy(), lotsRemaining

#### Description

`DiscountWindow.openWindow` sizes a window from the OLY balance at the moment it is called, and fixes that number for the 24 hours:

```solidity
uint256 lots = LOTS_PER_WINDOW;
uint256 stockLots = oly.balanceOf(address(this)) / LOT_SIZE;
if (lots > stockLots) lots = stockLots;
if (lots == 0) revert DiscountWindow__InsufficientStock();
...
lotsRemaining = lots;
```

Anyone can call it once the scheduled time has passed, and a balance of one lot is enough. The 100,000,000 OLY stock arrives through a bridge ticket from Ethereum, which can land late.

If the first window's date passes before the stock lands, anyone can send one 50,000-OLY lot to the contract and open the launch window with 1 lot instead of 40. OLY that arrives later is not added to the open window. The owner can no longer move the first window either, because `scheduleFirstWindow` reverts once a window has opened.

#### Impact

The launch window sells 1 lot instead of 40, and the other 39 lots cannot be offered until the next window, up to 28 days later. The one `buy` of that lot sets the opening price of the next window. No OLY or ETH is lost, and the sender gains nothing: it pays ETH to buy back the lot it sent.

This needs the first window's date to pass before the bridged stock lands, with the owner neither pausing nor rescheduling first. The launch steps bridge the stock before they schedule the first window for 30 days after the sale opens (`DEPLOYMENTS.md:194-195`).

#### Recommendation

In `openWindow`, do not open the first window until the balance covers a full window, `LOTS_PER_WINDOW * LOT_SIZE`.


#### Fix review

The first Discount Window requires a full set of lots before it can open. Later windows may sell the remaining stock. Assessed against the merged change and the pinned remediation source.

PR #192 · Patch 443d2ce · Merge db0481c

### L-04 | Low | Acknowledged | Once a token's rate reaches its floor, later losses are paid first come, first served

*Source issue #4*

#### Affected code

* `src/robinhood/guild/GuildPayouts.sol`, _pendingRate(), _bookRate(), _claimToken()

#### Description

`GuildPayouts._pendingRate` lowers a token's rate when the ledger holds less of that token than it owes, so everyone who is owed the token shares the loss. The rate has a floor of 1, and once it is there the function stops checking:

```solidity
function _pendingRate(address t, uint256 held) internal view returns (uint256 r) {
    r = rate(t);
    uint256 u = accounted[t];
    if (Math.mulDiv(u, r, WAD) <= held || r == 1) return r;
    r = Math.max(Math.mulDiv(held, WAD, u), 1);
}
```

The rate reaches 1 after one total loss of a token. From then on no later loss of that token is booked, and `_claimToken` pays claims in the order they arrive:
- The first claimers are paid in full.
- The claimer who empties the balance receives what is left and is still marked as fully claimed.
- The unpaid pots stay owed at full value, so new revenue goes to them and not to the running cycles.

This contradicts the NatSpec of `_bookRate`, which says "the loss falls on the entitlements open when it happened, whoever claims first, and later revenue does not repay it".

#### Impact

After a token's first total loss, each later loss of that token falls on whoever claims last, and a partly paid claim cannot be completed later. The total paid out does not change, only the split between members. This needs two separate issuer-side losses of the same token, the first one total, and no member can cause either.

#### Recommendation

When a loss takes a token's rate to the floor, void that token's old units and reset its rate to 1e18, so later losses are booked like the first one.


#### Fix review

The team documents the behavior after repeated losses on a payout token and retains the existing loss-accounting rule.

PR #220 · Patch e17e887 · Merge 9bc275f

### L-05 | Low | Partly fixed | A purchase with too little gas can park the vault's share instead of reverting

*Source issue #5*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, _push(), flush()
* `src/robinhood/farm/RHFarmKeeper.sol`, receive()
* `src/robinhood/farm/libs/RHFarmKeeperLib.sol`, distributeEth()
* `README.md`, line 156

#### Description

`GuildEthRouter._push` should revert when a send fails because the transaction had too little gas. It tests this by checking whether at most 1/64 of its gas is left after the failed call:

```solidity
(bool sent,) = to.call{value: amount}("");
if (sent) {
    emit Sent(to, amount);
} else {
    if (gasleft() <= gasBefore / 64) revert GuildEthRouter__InsufficientGas();
    pending[to] += amount;
    ...
```

That test works only when the destination itself runs out of gas. The vault's share goes to `RHFarmKeeper`, which passes the ETH through a proxy, its `receive` function, the library function `distributeEth` and one WETH deposit per WETH-paired farm. Each nested call holds back 1/64 of its gas. When a call deep in that chain runs out of gas, the calls above it hand back what they held, so the router is left with about 3/64 of its gas, more than the 1/64 the test looks for.

`_push` then treats the failure as a normal refusal. The purchase succeeds, but the vault's share (66% of a branch sale) is parked in `pending` and no farm is credited.

The README says of this check: "it stops an under-gassed call (a low `eth_estimateGas`) from silently parking a payment in `pending`" (`README.md:156`).

#### Impact

The vault's share of a sale stays in the router until someone calls `flush` with enough gas. A buyer can cause this on purpose on every purchase, and a wallet with a tight gas estimate can cause it by accident. No ETH is lost. The 3/64 the router gets back must pay for the rest of the split, so this needs the keeper's intake to cost about 1.5 million gas or more, which takes several dozen WETH-paired farms. 9 farms are enabled today, 6 of them WETH-paired, and nothing caps the number.

#### Recommendation

Before the push to the vault, require `gasleft()` to be above a fixed minimum that covers the keeper's largest expected intake, as `GuildRewardSplitter` does with `SPLIT_GAS`.


#### Fix review

The patch treats a failed nested transfer with low remaining gas as out of gas for the tested forwarding depth. It still uses a gas heuristic and adds no minimum gas requirement before the vault transfer. Assessed against the merged change and the pinned remediation source.

PR #202 · Patch 3f64af7 · Merge f0729ce

### L-06 | Low | Acknowledged | Taxed `claim` pays the buyer short and closes the entitlement

*Source issue #24*

#### Affected code

* `src/OLYAuction.sol`, claim(), bridgeToGuild()
* `src/OLY.sol`, _update(), setTransferTaxWhitelist(), MAX_TRANSFER_TAX_BPS
* `README.md`, line 160

#### Description

`OLYAuction.claim` records the buyer's full share as paid before it sends the OLY. It measures how much arrived, but only to report it in the `UserClaimed` event:

```solidity
userDeposits[msg.sender][cycle] = 0;
totalClaimedPerCycle[cycle] = totalClaimedPerCycle[cycle] + claimableAmount;
totalReservedTokens -= claimableAmount;
...
IERC20(address(oly)).safeTransfer(msg.sender, claimableAmount);
uint256 receivedAmount = IERC20(address(oly)).balanceOf(msg.sender) - balanceBefore;

emit UserClaimed(msg.sender, cycle, claimableAmount, receivedAmount);
```

OLY can charge a transfer tax of up to 10% (`MAX_TRANSFER_TAX_BPS`) when either side of a transfer is marked taxable (`OLY._update`). The OLY owner or a tax setter marks addresses with `setTransferTaxWhitelist`. If the auction or the buyer is marked, the claim delivers less than the share. The rest goes to the tax receiver, or is burned when no receiver is set. The buyer cannot claim again, because the deposit is already zero.

`bridgeToGuild` already reverts when a transfer arrives short. `claim` has no such check, although the README says of the auction and the gateway: "Both are untaxed and must stay that way." (`README.md:160`).

#### Impact

A buyer who claims while the tax applies loses up to 10% of the OLY they paid for and has no way to get it back. This needs the OLY owner or a tax setter to mark the auction or the buyer as taxable while the rate is above zero, and the rate is 0 today. The deployment plan retires the auction with no round run, so this matters only if a round runs first.

#### Recommendation

In `claim`, revert when `receivedAmount` is less than `claimableAmount`. The buyer can then claim once the tax is removed.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### L-07 | Low | Acknowledged | `setTaxRouter` can switch the ETH recipient during a running round

*Source issue #25*

#### Affected code

* `src/OLYAuction.sol`, setTaxRouter(), setAuctionDuration(), deposit(), isAuctionActive()

#### Description

`OLYAuction.setTaxRouter` accepts any non-zero address at any time, even while a round is open. `setAuctionDuration` refuses to run during a round, but this setter has no such check:

```solidity
function setTaxRouter(address _taxRouter) external onlyOwner {
    if (_taxRouter == address(0)) revert OLYAuction__ZeroAddress();
    address oldTaxRouter = address(taxRouter);
    taxRouter = TaxRouter(payable(_taxRouter));
    emit TaxRouterUpdated(oldTaxRouter, _taxRouter);
}
```

Every `deposit` forwards its ETH to `taxRouter` and reverts if that call fails. `isAuctionActive` looks only at time. So a switch during a round can go wrong in two ways:

- **The new router cannot receive ETH.** Every later bid reverts, although the round still shows as open. The bidders who got in before the switch share all of the round's OLY.
- **The new router is a plain wallet.** Bids go straight to it and skip the split to stakers, Buy & Burn and the other recipients.

#### Impact

If the new router cannot receive ETH, nobody else can bid until the owner restores it. If that does not happen before the round ends, the early bidders get the whole round at whatever they paid, and the protocol loses the ETH that later bidders would have paid. Later bidders keep their ETH. If the new router is a wallet, the bid ETH never reaches the split. This needs the owner to change the router during a round, to a wallet or to an address that cannot receive ETH. Rounds last 8 days by default. The deployment plan retires the auction with no round run, so this matters only if a round runs first.

#### Recommendation

In `setTaxRouter`, revert while `isAuctionActive()` is true, as `setAuctionDuration` does.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### L-08 | Low | Acknowledged | `setAuctionDuration` accepts any non-zero duration

*Source issue #26*

#### Affected code

* `src/OLYAuction.sol`, setAuctionDuration(), startDistribution(), claim(), isAuctionActive()

#### Description

`OLYAuction.setAuctionDuration` rejects only zero. It stores any other `uint40`, and `startDistribution` then sets the round's end to `timestamp + auctionDuration`:

```solidity
if (newDuration == 0) revert OLYAuction__InvalidAuctionDuration();

auctionDuration = newDuration;
```

Three kinds of wrong value break a round:

- **Too short.** With a duration of 1 second, only a bid in the same block as `startDistribution` gets in. That bidder receives the whole round for any amount of ETH.
- **Wrong unit.** With 8 days entered in milliseconds, the round lasts about 21.9 years. The bidders' ETH is already forwarded, and `claim` reverts until the round ends. `retire` and every later round are blocked for as long as `isAuctionActive` stays true. No function can shorten a running round.
- **Too large.** A value near the `uint40` limit makes the end time overflow, so `startDistribution` reverts until the owner resets the duration.

#### Impact

A round that is too short sells all its OLY to one bidder at any price. A round that is far too long freezes its OLY, its bidders' claims, `retire` and all later rounds for years, and only an upgrade repairs it. This needs the owner to set a wrong duration and then start a round, but nothing in the contract catches such a value. The deployment plan retires the auction with no round run, so this matters only if a round runs first.

#### Recommendation

In `setAuctionDuration`, revert unless the duration is between 1 hour and `CYCLE_DURATION`.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### L-09 | Low | Acknowledged | Auction rounds can still sell the 600M OLY meant to be burned once the Guild is funded

*Source issue #41*

#### Affected code

* `src/OLYAuction.sol`, startDistribution(), deposit(), share calculation, _releaseUnreservedTokensFromFailedAuctions(), retire()
* `OLYGuild-Whitepaper.md`, lines 64-65

#### Description

The Guild whitepaper promises that once the Guild's 400M is bridged, "the remaining 600,000,000 is burned and the auction can never run again" (`OLYGuild-Whitepaper.md:64-65`). The contract does not enforce the second half of that sentence.

`startDistribution` only holds back the part of the Guild's share that has not been bridged yet:

```solidity
uint256 unreserved = poolBalance - totalReservedTokens;
uint256 owedToGuild = GUILD_ALLOCATION - bridgedToGuild;
uint256 auctionable = unreserved > owedToGuild ? unreserved - owedToGuild : 0;
uint256 amountToDistribute = (auctionable * uint256(distributionBps)) / BPS;
```

Once both deposits are bridged, `owedToGuild` is 0, and the only thing that stops a new round is `retired`, which only `retire` sets. So after the last bridge call and before `retire`, or if `retire` is never called, the owner can start a round over the whole 600M. `retire` then burns only what no round has reserved for its buyers.

The round has no floor on what it sells for either. `deposit` takes any non-zero bid, a round only counts as failed when its total ETH is exactly zero (`_releaseUnreservedTokensFromFailedAuctions`), and every bidder gets `deposit * roundOly / totalEth` (share calculation). If nobody else bids during the 8-day window, a single bid of 1 wei takes the entire round.

In our test, after 300M goes to the Guild and 100M to the discount window, `startDistribution(10_000)` reserves 600,000,000 OLY. One 1 wei bid wins all of it, and `retire` burns 0. In the control run, `retire` right after the bridge burns the full 600,000,000.

#### Impact

Up to 600,000,000 OLY that holders are told will be burned can enter circulation instead, at whatever price the round clears, down to 1 wei when nobody else bids. Holders who priced OLY on the documented burn carry that extra supply. No user funds are taken, and it needs the trusted owner to start a round after the Guild is funded. The deployment plan retires the auction without running any round, so the gap is in the guarantee rather than the plan: nothing in the code holds the owner to it.

#### Recommendation

Make `startDistribution` revert once `bridgedToGuild == GUILD_ALLOCATION`, so the remaining 600M can only be burned. If rounds must stay possible, add a reserve price or a minimum total ETH per round, and release a round that misses it the same way as a zero-bid round.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### L-10 | Low | Fixed | DeployGuild never checks that the staker ledger is the ledger the farm keeper pays

*Source issue #43*

#### Affected code

* `script/robinhood/DeployGuild.s.sol`, _validate(), _check()
* `src/robinhood/guild/GuildEthRouter.sol`, NatSpec, initialize(), _split()
* `src/robinhood/guild/GuildRewardSplitter.sol`, initialize(), distribute()

#### Description

The deploy script knows the staker ledger is the one address it cannot get wrong. Its own comment says so, but the check under it only asks whether the address has code (`DeployGuild.s.sol:118-123`):

```solidity
        // A typo here could only be fixed by an upgrade (the burn sink has no setter) or would brick
        // every splitter distribute (the staker ledger must answer `sync`).
        require(p.farmKeeper.code.length != 0, "farmKeeper has no code");
        require(p.buyNBurn.code.length != 0, "buyNBurn has no code");
        require(IBuyNBurnOly(p.buyNBurn).oly() == p.oly, "buyNBurn burns another OLY");
        require(p.stockPayouts.code.length != 0, "stockPayouts has no code");
```

Every core contract has code, so a wrong core contract in `p.stockPayouts` or `p.farmKeeper` passes. `_check` then compares the stored values with the same parameters, so it confirms the wrong wiring. Neither value can be corrected afterwards: the router's `uniswapVault` and the splitter's `stakerPayouts` are set in `initialize` and have no setter.

The worst slip is swapping the two fields. The router then treats StockPayouts as the Uniswap vault and pushes the vault leg of every sale to it (`_split`): 52% of the founding remainder, 66% of branch and discount-window sales, and 50% of Seat sales. StockPayouts has a `receive`, so every push succeeds, against the router's own rule that "No Guild ETH goes straight to member or staker payouts" (`GuildEthRouter.sol:21-22`). At the same time the splitter's staker ledger is RHFarmKeeper, which has no `sync`, so `distribute` holds back every harvest:

```solidity
            if (!_trySync(stakerPayouts, one) || !_trySync(guildPayouts, one)) continue;
```

The same gap lets through two smaller slips. RHBuyNBurn pasted into `stockPayouts` has no `sync` either, so every harvest stays in the splitter. A contract with a permissive fallback answers `sync` without booking anything, so the stakers' half of every harvest lands where no staker can claim it.

In our test, with the two fields swapped, `run` and `_check` pass. Thirty founding NFTs sell for 9 ETH and StockPayouts receives 3.744 ETH, a 1 ETH branch payment sends it another 0.66 ETH, and the real vault receives nothing. After the keeper is pointed at the splitter, a 680-token harvest stays in the splitter and members and stakers get 0. With RHBuyNBurn as the ledger, the same 680 tokens stay put. With a permissive-fallback ledger, 10 ETH of revenue sends 5 ETH to members and 5 ETH into a contract with no payout logic. The control with the real StockPayouts books the 5 ETH for stakers.

#### Impact

With the fields swapped, the vault share of all Guild ETH goes to L1 stakers instead of the Uniswap vault, so the vault never grows from Guild sales and members lose the revenue it would have earned them. Every harvest is held in the splitter as well. The other slips freeze both halves of every harvest, or lose the stakers' half. It takes a trusted deployer to pass a wrong address, and the owner can repair the wiring by upgrading the router and the splitter, but ETH already pushed to the wrong contract stays there.

#### Recommendation

In `_validate`, check that the staker ledger is the ledger the farm keeper pays, for example `require(RHFarmKeeper(payable(p.farmKeeper)).payouts() == p.stockPayouts, "stockPayouts is not the keeper's ledger")`. This one check rejects the swap, RHBuyNBurn and any other contract in either field.


#### Fix review

The deployment check compares the configured staker ledger with the farm keeper payout destination. Assessed against the merged change and the pinned remediation source.

PR #211 · Patch 0a3158c · Merge 6a3d322

### L-11 | Low | Partly fixed | Owner and genesis addresses are not checked to be usable on chain 4663

*Source issue #44*

#### Affected code

* `script/robinhood/DeployGuild.s.sol`, _validate(), _handOver(), _check()
* `src/robinhood/guild/GuildEthRouter.sol`, setGenesis(), withdrawGenesis()

#### Description

`DeployGuild` checks the owner and the genesis wallet only for zero (`DeployGuild.s.sol:106-107`):

```solidity
        require(p.owner != address(0), "owner=0");
        require(p.genesisWallet != address(0), "genesisWallet=0");
```

Nothing checks that either address can actually send a transaction on chain 4663. That matters because both roles only work when the address itself acts. The router lets only the genesis address withdraw its share or hand the role on (`GuildEthRouter.sol:148-156`):

```solidity
    function setGenesis(address newGenesis) external {
        if (msg.sender != genesis) revert GuildEthRouter__OnlyGenesis();
        if (newGenesis == address(0)) revert GuildEthRouter__ZeroAddress();
        emit GenesisChanged(genesis, newGenesis);
        genesis = newGenesis;
    }

    function withdrawGenesis() external nonReentrant {
        if (msg.sender != genesis) revert GuildEthRouter__OnlyGenesis();
```

The owner hand-over is two-step, and `_check` only confirms that `pendingOwner` was set, not that it can ever accept.

The realistic way in is a Safe address reused across chains. A Safe exists only where it was deployed, so the Ethereum address of the team's Safe has no code on a new chain and nobody can act from it there. The same gap accepts a contract that can never make the call, such as the farm keeper pasted into `genesisWallet`: RHFarmKeeper has no function that calls the router.

In our test, with a codeless genesis wallet, 9 ETH of founding sales and 10 ETH of branch sales leave the router owing it 2 ETH, and `withdrawGenesis` and `setGenesis` from the owner revert with `OnlyGenesis`. With the farm keeper as genesis wallet, the router books 1.8 ETH of 9 ETH of founding sales, and the same calls from the Guild owner, the deployer and the keeper owner all revert. With a codeless owner, `run` and `_check` pass, all eight contracts keep the deployer as `owner`, and the deployer upgrades OLYGuild afterwards.

#### Impact

With an unusable genesis wallet, the whole genesis share, 20% of founding proceeds and 2% of every later sale, builds up in the router with no way out: 2 ETH in our test, and up to 60 ETH for a full founding sale at the public end price. With an unusable owner, the hand-over never completes and the deployer key, which the script means to retire, keeps full owner and upgrade power over every Guild contract. No ETH is lost for good. The owner can upgrade the router to release the genesis share, the team can deploy the Safe at the same address on chain 4663 if its factory and salt allow it, and the deployer, still the owner, can propose a different owner. It needs a trusted deployer to pass an address that does not work on this chain.

#### Recommendation

In `_validate`, require `p.owner.code.length != 0` and `p.genesisWallet.code.length != 0` (or let an EOA through only behind an explicit flag), and reject a genesis wallet equal to any other address in `Params`. In `_check`, warn when the owner has not yet accepted.


#### Fix review

The script rejects genesis wallets that share certain deployment addresses and reports whether the owner and genesis addresses have code. A code-free address is still accepted without a separate opt-in. Assessed against the merged change and the pinned remediation source.

PR #212 · Patch 83097a5 · Merge 4ea2d49

### L-12 | Low | Fixed | A payout genesis in milliseconds passes the deploy checks and freezes every member payout

*Source issue #45*

#### Affected code

* `script/robinhood/DeployGuild.s.sol`, _validate()
* `src/robinhood/guild/GuildPayouts.sol`, initialize(), currentCycle(), cycleEnd(), rollover(), _claim()

#### Description

The only check on the payout calendar is a lower bound (`DeployGuild.s.sol:112-114`):

```solidity
        // Payout cycles are fixed here and only an upgrade could move them, so pick the founding
        // sale's opening before deploying and don't let 0 silently mean "now".
        require(p.payoutsGenesis > block.timestamp, "payoutsGenesis must be the sale opening + 2 days");
```

A timestamp in milliseconds is a thousand times the intended value and always in the future, so it passes. `GuildPayouts.initialize` stores it as given, and every cycle is measured from it (`GuildPayouts.sol:119-121`):

```solidity
    function cycleEnd(uint256 s, uint256 c) public view returns (uint256) {
        return genesis + (c + 1) * cycleLength(s);
    }
```

Both `claim` and `rollover` revert with `GuildPayouts__CycleNotEnded` until that end is reached (`rollover`, `_claim`), and the calendar has no setter. Agentic #10 asks `_check` to compare the stored genesis with `payoutsGenesis`. That fix does not catch this case, because the stored value equals the parameter: the parameter itself is in the wrong unit.

In our test the deploy takes `payoutsGenesis = 1,767,398,400,000`, which is 2026-01-03 in milliseconds. The first 28-day cycle ends around the year 57,976. A member buys an NFT and 10 ETH of vault revenue reaches `GuildPayouts`, 2.5 ETH booked into cycle 0 of each of the four schedules. Three years later all four schedules are still in cycle 0, `claim` and `rollover` both revert, and the 10 ETH is still held. In the control run, with the same date in seconds, the first cycle ends 28 days after genesis.

#### Impact

No member can claim any payout, and the members' half of every vault harvest piles up in `GuildPayouts`. The ETH is not lost: the owner can upgrade `GuildPayouts` to a sane genesis and release the pot in full. It takes a trusted deployer to pass the genesis in the wrong unit, for example copied from JavaScript's `Date.now()`, and to miss the genesis that `_report` prints before revenue starts to arrive. The known issue that payout dates are fixed at deploy assumes the date is at least in the right unit.

#### Recommendation

Add an upper bound next to the lower one in `_validate`, for example `require(p.payoutsGenesis < block.timestamp + 365 days, "payoutsGenesis too far in the future")`.


#### Fix review

The deployment check rejects payout genesis timestamps at least 365 days ahead. Assessed against the merged change and the pinned remediation source.

PR #213 · Patch 997aa8d · Merge 036cdaa

### L-13 | Low | Fixed | Guild module setters accept a duplicate address, the Guild itself or another Guild's module, and only an upgrade can undo it

*Source issue #46*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, _setOnce(), module setters, mintNft(), creditLedger(), _notifyPayouts()
* `src/robinhood/guild/DiscountWindow.sol`, initialize(), buy()
* `script/robinhood/DeployGuild.s.sol`, _check()
* `audits/ACKNOWLEDGED.md`, line 58

#### Description

Every Guild module setter goes through `_setOnce`, which rejects only the zero address and a slot that is already set:

```solidity
    function _setOnce(address current, address next, bytes32 module) internal returns (address) {
        if (next == address(0)) revert OLYGuild__ZeroAddress();
        if (current != address(0)) revert OLYGuild__AlreadySet();
        emit ModuleSet(module, next);
        return next;
    }
```

It never checks that the address differs from the other module slots or from the Guild itself, and it never checks that the module belongs to this Guild. Each of these slips breaks part of the Guild for good, because a slot cannot be set twice.

A contract wired into two slots is the first case. `mintNft` tests the caller against `guildMint` before `guildSeatAuction`:

```solidity
        if (msg.sender == guildMint) {
            if (epochOne != 0) revert OLYGuild__FoundingClosed();
            if (lastNftId >= FOUNDING_NFTS) revert OLYGuild__FoundingSoldOut();
        } else if (msg.sender == guildSeatAuction) {
            if (epochOne == 0) revert OLYGuild__FoundingOpen();
```

So a contract in both slots is always treated as the founding sale, and once epoch one starts every Seat sale reverts with `OLYGuild__FoundingClosed`. If `payouts` is the Guild's own address, `_notifyPayouts` calls a hook the Guild does not have, and every mint, `addBranch` and `retireBranch` reverts.

A module built for another Guild is the second case. Each module stores its Guild once in `initialize`, and no setter compares that back-link with `address(this)`. The discount window also keeps its own token pointer, which `initialize` checks only against zero. `buy` approves that token while the Guild pulls its own in `creditLedger`, so a mismatch makes every buy revert at the pull.

In our tests, one sale contract set as both `guildMint` and `guildSeatAuction` mints a founding Seat, epoch one starts, and its Seat sale reverts with `OLYGuild__FoundingClosed` on each of the next three days. `setGuildSeatAuction` with a new address reverts with `OLYGuild__AlreadySet`. With `payouts` set to the Guild itself, the first founding mint reverts and `setPayouts` with a correct hook reverts. With a discount window initialized on a second token, the 100,000,000 OLY stock arrives and the first window opens with 40 lots, but a member's buy reverts with `ERC20InsufficientAllowance(guild, 0, 50,000e18)`. With a window built for another Guild, the buy reverts with `ERC721NonexistentToken`. In both window cases the stock stays in the window and `setDiscountWindow` refuses a replacement. A last test wires the five modules of one Guild into a fresh Guild, and all five setters accept them.

#### Impact

One wiring slip disables a core function until the owner upgrades the contracts. With one address in the sale and Seat-auction slots, the Guild never sells another Seat after the founding sale. With `payouts` pointing at the Guild, no Seat can be minted and no branch added or retired. With a mismatched discount window, members cannot buy and the 100M OLY stock is stuck in the window. No ETH or OLY is taken, and the stock is lost for good only if upgrades have been renounced. The scripted deployment does not hit this: `DeployGuild._check` confirms every slot, every back-link and both token pointers. It takes the trusted owner wiring a module by hand, from the multisig or after a redeploy. That the modules are set once is acknowledged (`ACKNOWLEDGED.md:58`). The missing on-chain checks are what turn a typo into an upgrade.

#### Recommendation

Validate the module in `_setOnce` or each setter: revert when `next == address(this)`, when `next` equals any other module slot, and when the module's `guild()` is not this Guild. In `setDiscountWindow`, also require the window's `oly()` to equal the Guild's `oly`, or drop the window's separate token pointer and read the token from the Guild.


#### Fix review

Module setters reject self-addresses, duplicates, and modules for another Guild. The Discount Window must also use the same OLY token. Assessed against the merged change and the pinned remediation source.

PR #207 · Patch 6698a68 · Merge 592631a

### L-14 | Low | Partly fixed | Buy & Burn V2 is pinned once with no check that it is a contract that accepts ETH

*Source issue #47*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, setBuyBurnV2(), initialize(), _split(), flush(), _push()
* `script/robinhood/DeployGuild.s.sol`, V1 checks in _validate()

#### Description

The deploy script refuses a Buy & Burn V1 that has no code or burns another OLY (`DeployGuild.s.sol:121-122`). V2 gets no such check. It is deferred at deploy and pinned later by `setBuyBurnV2`, which tests only for zero and for a second call:

```solidity
    /// @notice Pin Buy & Burn V2 (once). From the next payment it gets its own 16%.
    function setBuyBurnV2(address _buyBurnV2) external onlyOwner {
        if (_buyBurnV2 == address(0)) revert GuildEthRouter__ZeroAddress();
        if (buyBurnV2 != address(0)) revert GuildEthRouter__BuyBurnV2AlreadySet();
        buyBurnV2 = _buyBurnV2;
        emit BuyBurnV2Set(_buyBurnV2);
    }
```

`initialize` stores a non-zero V2 with no check at all. From then on `_split` pushes 16% of every sale to V2 with a plain call, and the pin can never be changed. Three kinds of target go wrong:

- An address with no code on chain 4663, such as V2's address on another network. Every push succeeds, so nothing is parked or flagged, and the ETH sits at an address that can never burn it or send it back.
- A contract that refuses plain ETH: a V2 that takes ETH only through a named function, a paused V2, or the router itself. `_push` parks each share in `pending[V2]`, and `flush` can only send it back to the same address, which refuses again.
- A V2 whose `receive` needs more gas than the router forwards. `_push` reverts with `GuildEthRouter__InsufficientGas`, and with it every sale.

In our test, a codeless V2 receives 1.6 ETH from ten 1 ETH sales while the router records no failure, and `initialize` accepts a codeless V2 that then takes 0.16 ETH of a 1 ETH sale. With the router as V2, 1.6 ETH is parked and `flush(router)` reverts. A V2 with only a payable `buyAndBurn()` freezes 0.0784 ETH from one founding mint, one branch sale and one Seat sale, and `flush`, a second `setBuyBurnV2` and `distribute` all revert. Over one day of floor-priced branch sales and one discount window, the same V2 collects 1.088 ETH. Branch days alone come to about 116.8 ETH a year. A V2 that loops in `receive` makes a founding mint, a branch purchase and a Seat sale each revert at 10,000,000 gas.

#### Impact

16% of all Guild revenue goes where it can never be burned. With a codeless V2 that ETH is lost for good, since no upgrade of the router can pull it back, unless the team can later deploy a contract at that exact address. With a V2 that refuses, it is frozen in the router until the owner upgrades it. With a gas-heavy V2, the Guild cannot sell anything until the router is upgraded, though buyers keep their ETH. It takes the trusted owner to pin the wrong target. That V2 is pinned once is by design. The gap is that nothing checks the target at that one moment.

#### Recommendation

In `setBuyBurnV2`, and in `initialize` when V2 is non-zero, require `_buyBurnV2.code.length != 0` and `_buyBurnV2 != address(this)`, and probe it with a plain call under a fixed gas limit before storing it. Apply the V1 `oly()` check from `DeployGuild` in whatever script pins V2.


#### Fix review

Both setup paths reject code-free and conflicting V2 addresses. They do not establish whether the configured contract accepts ETH. Assessed against the merged change and the pinned remediation source.

PR #201 · Patch f911e5c · Merge bec3bee

### L-15 | Low | Acknowledged | Removing a farm books Guild sale ETH as members' revenue

*Source issue #48*

#### Affected code

* `src/robinhood/farm/RHFarmKeeper.sol`, removeFarm(), receive()
* `src/robinhood/farm/libs/RHFarmKeeperLib.sol`, removeFarmAssets()
* `src/robinhood/guild/GuildRewardSplitter.sol`, distribute()
* `src/robinhood/guild/GuildEthRouter.sol`, _split()
* `README.md`, line 157

#### Description

The README says Guild ETH stays out of payouts and that members and L1 stakers share the vault's harvests through `GuildRewardSplitter` (`README.md:157`). Removing a farm crosses it.

The router sends the vault share of every Guild payment, 66%, 52% or 50% depending on the sale, to the farm keeper (`_split`), and the keeper's `receive` credits it to its farms. `removeFarm` then sends a farm's whole balance, principal and fees together, to `payouts`:

```solidity
        // Route balances + accumulated fees to the payout ledger. L1 splits these between
        // BuyAndBurn (ETH) and the StakingVault (ERC20); neither contract exists on this chain.
        (uint256 ethAmount, uint256 stakerAmount0, uint256 stakerAmount1) = RHFarmKeeperLib.removeFarmAssets(
            RHFarmKeeperLib.RemoveFarmAssetsParams({
                amount0: farm.currency0Balance,
                amount1: farm.currency1Balance,
                nativeBalance: farm.nativeBalance,
                accFee0: accumulatedFees.accumulatedFeeCurrency0,
                accFee1: accumulatedFees.accumulatedFeeCurrency1,
                curr0: curr0,
                curr1: curr1,
                payouts: payouts
            }),
            isWethToken
        );
```

After launch step 6, `payouts` is the reward splitter. The splitter has no notion of principal: `distribute` splits whatever balance it holds 50/50, so the Guild sale ETH inside the farm is booked as members' revenue and stakers' revenue like any harvest. Before the splitter, a removed farm's balance already went to the L1 stakers' ledger. What is new is that Guild sale ETH now reaches the members' ledger too.

The real keeper needs live Uniswap pools, so our test uses a one-farm stand-in that follows the keeper's money flow, with the real router, splitter, `GuildPayouts` and `StockPayouts`. The farm holds 20 ETH and 2,000,000 OLY of liquidity and 0.5 ETH and 5,000 OLY of fees. A buyer pays the router 10 ETH for branches and 6.6 ETH reaches the farm. When the keeper owner removes the farm, the splitter pays 13.55 ETH and 1,002,500 OLY to each ledger. Of the 13.55 ETH booked as members' revenue, 3.3 ETH is Guild sale ETH, and another 3.3 ETH goes to the stakers' ledger. In the control run, a harvest of the same farm pays out only 0.34 ETH and 3,400 OLY, 68% of the fees, and keeps the principal.

#### Impact

Every farm removal turns the Guild sale ETH in that farm into payouts: per 10 ETH of branch or discount-window sales, 3.3 ETH is booked for members and 3.3 ETH for stakers. No ETH is lost or frozen, and members and stakers can claim what is booked. The harm is to the documented design: protocol-owned liquidity that should stay out of payouts is paid out as revenue, and once booked into a `GuildPayouts` cycle it can only be pulled back by an upgrade. It happens on a normal management action by the trusted keeper owner, with no attacker involved.

#### Recommendation

In `removeFarm`, send only the accumulated fees (or their staker share, as a harvest does) to `payouts`, and send the withdrawn balances and native ETH to a principal destination, such as the keeper itself for redeployment into another farm or a treasury set by the owner.


#### Fix review

The team plans a separate farm keeper change before removing a farm after launch. The reviewed revision records the risk.

PR #220 · Patch e17e887 · Merge 9bc275f

### L-16 | Low | Fixed | A late window opening skips the next due window by a full cadence

*Source issue #50*

#### Affected code

* `src/robinhood/guild/DiscountWindow.sol`, openWindow(), setPaused() NatSpec
* `OLYGuild-Whitepaper.md`, lines 348-349, lines 351-352

#### Description

The whitepaper promises that "the 28-day calendar holds even if a window opens late: the next one is still due 28 days after this one was due" (lines 348-349). The only windows it allows to be skipped are those that came due during a pause, and the `setPaused` NatSpec says the same:

```solidity
/// @notice Emergency stop: no window opens and nothing sells while paused. The calendar keeps
///         running: after a pause the window that came due can still open, late, and any
///         others that came due meanwhile are skipped, never made up.
```

`openWindow` goes further. Its own comment says that when the next due date falls before the late window closes, it skips to the first date after:

```solidity
// Keep the calendar: the next window is due a cadence after this one was due, however late
// this one opened. If that date falls before this window closes, skip to the first after.
next += CADENCE;
if (next < end) next += ((end - next + CADENCE - 1) / CADENCE) * CADENCE;
nextWindowStart = next;
```

That drops a window that never came due during any pause. A window due on day 0 and opened on day 27.5 closes on day 28.5. The next one is due on day 28, only 12 hours inside the late window, yet the code moves it to day 56 instead of letting it open when the late window closes. The code does what its comment says, but the comment describes a rule that neither the NatSpec nor the whitepaper allows.

In our test, the owner pauses the window from day 0 to day 27.5, and anyone then opens the day-0 window late, as the NatSpec allows. It closes on day 28.5 and `nextWindowStart` is day 56. On day 28.5, `openWindow` reverts with `DiscountWindow__TooEarly`, and only one window opens in the first 56 days. The same happens with no pause when nobody opens the day-0 window until day 27.5. In the control run, a window opened 3 days late keeps its day-28 successor.

#### Impact

Members lose one window of 40 lots (2,000,000 OLY) from the calendar each time this happens, and the ETH that window would have raised for the router comes a month later. No OLY is lost: the lots stay in the stock and sell in later windows. It only happens when a window opens in the 24-hour band between 27 and 28 days after it was due, either because the trusted owner ends an emergency pause in that band or because nobody opens a discounted window for 27 days.

#### Recommendation

Drop the skip: set `nextWindowStart = next + CADENCE`, and in `openWindow` revert while the previous window is still open (`block.timestamp < windowStart + DURATION`). The window due on day 28 then opens on day 28.5, right after the late one closes. Update the comment to match.


#### Fix review

The next due window stays on the calendar when its due time falls inside an open window. It can open when the current window closes. Assessed against the merged change and the pinned remediation source.

PR #193 · Patch a560ffb · Merge 41a7cf6

### L-17 | Low | Acknowledged | The bridge postage check accepts tickets that cannot run on Robinhood Chain

*Source issue #51*

#### Affected code

* `src/OLYAuction.sol`, bridgeToGuild()
* `script/ethereum/UpgradeOLYAuctionGuildBridge.s.sol`, lines 37-39, lines 45-48

#### Description

`bridgeToGuild` tells the operator that its postage check stops a bad ticket on Ethereum:

```solidity
// Exactly the ticket's postage, so a mis-sized ticket fails here rather than on Robinhood Chain
if (msg.value != maxSubmissionCost + maxGas * gasPriceBid) revert OLYAuction__WrongValue();
```

The check only compares `msg.value` with the caller's own inputs, so it holds for any `maxGas` and `gasPriceBid` as long as the value matches, including zero for both. Nothing compares `maxGas` with the gas a token deposit needs, or `gasPriceBid` with Robinhood Chain's base fee. Those are exactly the tickets that cannot redeem by themselves on Robinhood Chain. The amount is then booked against the recipient's cap (lines 322-323), so a correct ticket cannot be sent in its place.

The upgrade script gives the stakes. It sizes the ticket at 300,000 gas and a 0.1 gwei bid against a 0.02 gwei base fee (lines 45-48), and it warns that a ticket that expires "leaves the OLY locked in the gateway escrow for good, still counted toward the 400M" (lines 37-39).

In our test, `bridgeToGuild` accepts three tickets that cannot run on their own: the Guild's 300,000,000 OLY with `maxGas = 0` and `gasPriceBid = 0`, the window's 100,000,000 OLY with a 0.01 gwei bid against the 0.02 gwei base fee, and the Guild's 300,000,000 OLY with a 1,000 gas limit. Each one books the full amount. After the zero-gas ticket, the escrow holds the 300,000,000 OLY, `bridgedTo[guild]` is 300,000,000, and a correct follow-up ticket for the Guild reverts with `ExceedsGuildAllocation`.

#### Impact

A ticket that cannot redeem by itself waits on Robinhood Chain, and anyone can redeem it by hand or extend it within 7 days. Only if nobody does so do the 300,000,000 OLY Guild budget (or the 100,000,000 OLY window stock) stay in the Ethereum escrow for good, while the cap counts them as delivered. The Guild would then never hold its budget, `OLYGuild.startIssuance` could not pass, and OLYAuction has no way to send a replacement. This needs the trusted owner to submit a ticket with too little gas or too low a bid, which the project's script does not do, and then a second failure: no manual redeem for 7 days. The comment makes the first mistake more likely by telling the operator the contract would catch it.

#### Recommendation

Reject a `maxGas` below a floor that covers a token deposit with margin (for example 100,000) and a `gasPriceBid` below a configured floor of at least Robinhood Chain's base fee. Reword the comment to say the check only covers the value identity and cannot see the L2 base fee.


#### Fix review

The team relies on the launch script’s bid and gas settings and on manual redemption for tickets that miss auto-redeem.

PR #220 · Patch e17e887 · Merge 9bc275f

### L-18 | Low | Acknowledged | The bridge cap follows argument position, so swapped recipients cut the Guild to 100M OLY

*Source issue #52*

#### Affected code

* `src/OLYAuction.sol`, setGuildRecipients(), bridgeToGuild(), retire()
* `script/MigrateOwnershipToTimelock.s.sol`, line 88
* `script/DeployOLYGovernor.s.sol`, line 73

#### Description

`setGuildRecipients(guild, discountWindow)` stores the two Robinhood Chain addresses by argument position, and a slot is locked as soon as anything is bridged to it:

```solidity
if (bridgedTo[guildRecipient] != 0 && guild != guildRecipient) revert OLYAuction__RecipientsLocked();
if (bridgedTo[windowRecipient] != 0 && discountWindow != windowRecipient) {
    revert OLYAuction__RecipientsLocked();
}
guildRecipient = guild;
windowRecipient = discountWindow;
```

`bridgeToGuild` then takes the cap from whichever slot `to` sits in when the call runs:

```solidity
uint256 cap;
if (to == guildRecipient) cap = GUILD_ISSUANCE;
else if (to == windowRecipient) cap = WINDOW_STOCK;
else revert OLYAuction__UnknownRecipient();
uint256 toRecipient = bridgedTo[to] + amount;
if (toRecipient > cap) revert OLYAuction__ExceedsGuildAllocation();
```

Neither function checks which address is really the Guild, and the bridge call does not say which role it was meant for. If the owner passes the arguments swapped and bridges the window's 100,000,000 OLY first, that bridge passes under the Guild's 300,000,000 cap and locks the window in the Guild's role. The correction then reverts, and the Guild sits under the window's 100,000,000 cap. Bridging the Guild first, as the upgrade script lists it, would expose the swap with a revert, but nothing enforces that order.

The same flaw lets a third party lock a wrong pinning. The repository hands OLYAuction to a `TimelockController` (MigrateOwnershipToTimelock.s.sol:88) whose executor role is open to anyone (DeployOLYGovernor.s.sol:73). If the pins were scheduled swapped and the team schedules a correction, a bridge operation that is already Ready can be executed by anyone before the correction's delay runs out, and it locks the swap in place.

In our test, with the pins swapped, `bridgeToGuild(window, 100,000,000)` is accepted, `setGuildRecipients(guild, window)` reverts with `RecipientsLocked`, and `bridgeToGuild(guild, 300,000,000)` reverts with `ExceedsGuildAllocation`. Because `retire` needs the full 400,000,000 bridged, the pool can only be retired after the Guild gets 100,000,000 OLY and the window 300,000,000, which is 6,000 lots instead of 2,000. Under a timelock with a 2-day delay and an open executor, a stranger executes the Ready window bridge before the correction, with the same result.

#### Impact

The Guild can receive at most 100,000,000 of its 300,000,000 OLY budget from the pool, so `OLYGuild.startIssuance`, which needs the full budget, cannot pass and epoch one cannot start until OLYAuction is upgraded. The discount window would hold three times its intended stock. No OLY is lost, and nobody profits. It needs the trusted owner to swap the two addresses and bridge the window first, or, under the open-executor timelock, to leave a Ready bridge operation uncancelled after scheduling a correction. A canceller can cancel that operation at once and avoid the race. The live owner is an EOA, so the timelock case is the planned configuration rather than today's.

#### Recommendation

Make the bridge call name the role it is for: add an expected-role argument to `bridgeToGuild` and revert unless `to` sits in that slot, so a swapped pin makes the bridge revert instead of locking it in. Requiring each recipient's first bridge to equal its full cap (300,000,000 for the Guild, 100,000,000 for the window) catches the same swap. Under a timelock, schedule the pins and their bridges as one `scheduleBatch` operation so a correction cancels both together.


#### Fix review

The team relies on owner execution with the deployment output and the script’s recipient checks.

PR #220 · Patch e17e887 · Merge 9bc275f

### L-19 | Low | Acknowledged | The rounded-down haircut rate moves value from older units to the running cycles

*Source issue #53*

#### Affected code

* `src/robinhood/guild/GuildPayouts.sol`, _bookRate(), _pendingRate(), sync()

#### Description

The `_bookRate` NatSpec says a booked shortfall cuts every open unit so that "the loss falls on the entitlements open when it happened". The cut is larger than the loss, though, and the excess goes to the running cycles. `_pendingRate` rounds the new rate down:

```solidity
function _pendingRate(address t, uint256 held) internal view returns (uint256 r) {
    r = rate(t);
    uint256 u = accounted[t];
    if (Math.mulDiv(u, r, WAD) <= held || r == 1) return r;
    r = Math.max(Math.mulDiv(held, WAD, u), 1);
}
```

After the booking, the open units are worth up to `accounted / 1e18 + 1` base units less than the ledger holds. The same `sync` call then treats that gap as new revenue and books it into the current cycle of every schedule:

```solidity
uint256 r = _bookRate(t, bal);
uint256 owed = Math.mulDiv(accounted[t], r, WAD, Math.Rounding.Ceil);
if (bal <= owed) continue;
uint256 quarter = Math.mulDiv(bal - owed, WAD, r) / SCHEDULES;
if (quarter == 0) continue;
uint256 units = quarter * SCHEDULES;
accounted[t] += units;

for (uint256 s; s < SCHEDULES; ++s) {
    pot[s][currentCycle(s)][t] += quarter;
```

Value that belongs to the holders of older units moves to the current cohort. The share that moves is `(exact rate - r) / exact rate`: a few base units when the rate is near 1e18, and a large part of what is left when the rate is in the single digits. This is separate from the rate floor in #4 and the claim remainders in #6.

In our test, Alice is owed from cycle 0 and Bob is in the running cycle 1. At a normal rate, the balance falls to 2,000e18 + 1 against 3,000e18 owed. The rate is booked at 666,666,666,666,666,666, the open units keep 2,001 wei less than is held, and Alice receives 500e18 − 500 wei against her 500e18 share while Bob receives 499 wei. After a near-total loss, 2,999 wei are held against 1,000e18 units. The rate is booked at 2 instead of 2.999, Alice receives 500 wei against her 749-wei share, and Bob's running cycle takes 249 wei.

#### Impact

Members owed older payouts lose part of what is left of a token after each haircut, and members of the running cycles gain it. No token leaves the ledger. At normal rates the amount is dust, a few hundred wei per booking on an 18-decimal token. It becomes a material share only after a token has already lost most of its value in the ledger, and every booking needs a fresh loss of the payout token outside the protocol, which no actor inside the protocol can cause or repeat.

#### Recommendation

Store the rate at higher precision, for example 1e36, so the rounding gap is negligible at any rate. Alternatively, keep the remainder `held - accounted * r / 1e18` in a per-token variable that `sync` excludes from new revenue.


#### Fix review

The team accepts the wei-level rounding effect following a token loss.

PR #220 · Patch e17e887 · Merge 9bc275f

### L-20 | Low | Open | Remainders dropped in `_accrue` and `_release` stay in the Guild with no owner

*Source issue #54*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, _accrue(), _release(), retireBranch() last exit, _settle()

#### Description

`OLYGuild` spreads new issuance and redistributed fees over the branches through `accPerBranch`, and both updates floor their division and throw the remainder away. `_accrue` marks the full new amount as issued but adds only the floored per-branch part:

```solidity
uint256 issued = GuildMath.issuedAt(issuanceClock);
uint256 prev = issuedAccounted;
if (issued <= prev) return;
issuedAccounted = issued;
accPerBranch += ((issued - prev) * ACC_PRECISION) / total;
```

`_release` removes the whole `due` from `releasePending` but adds only `due / totalBranches`:

```solidity
function _release() internal {
    uint256 pending = releasePending;
    if (pending == 0 || block.timestamp == lastRelease) return;
    uint256 due = _releasable(pending);
    releasePending = pending - due;
    lastRelease = block.timestamp;
    accPerBranch += due / totalBranches;
}
```

Neither remainder is stored or added to the next update. The only clean-up is on the last exit, and it burns only what is still in `releasePending`:

```solidity
if (total == 0) {
    // Nobody is left to receive what earlier retirements were still releasing.
    burned += releasePending / ACC_PRECISION;
    releasePending = 0;
```

So OLY already issued to the branches or redistributed to them can end up in no ledger and is never burned. The per-Seat sub-wei remainder in `_settle` is documented as staying in the Guild, and rounding against the Seats is the right direction. The gap is that nothing ever collects these leftovers: the last exit does not burn them, and they are not returned to the unissued budget.

In our test, three one-branch Seats share a redistributed fee of 1 wei. `_release` raises `accPerBranch` by 333,333,333,333,333,333, each Seat's ledger reads 0, all three exit with nothing, and the 1 wei stays in the Guild with no Seat left. In a second run, three Seats buy branches at odd times over about 380 days of issuance and then retire everything. The Guild issued 97,877,901.17 OLY to the branches, and members received or burned all of it except 29 wei, which stay in the Guild above the unissued budget. Other runs leave nothing, so the amount depends on how the divisions fall.

#### Impact

A few wei of issued or redistributed OLY end up owned by no Seat and are never burned, so the Guild's balance ends slightly above everything it owes. The amounts are tiny, under 1 wei per update, 1 wei and 29 wei in our runs, and members receive at most these few wei less than was issued to them. No actor can steer or grow the residue.

#### Recommendation

Carry the remainders forward. In `_accrue`, keep `((issued - prev) * ACC_PRECISION) % total` and add it to the next increment's numerator. In `_release`, leave `due % totalBranches` in `releasePending`. On the last exit after epoch one, burn the balance above the unissued budget instead of only `releasePending / ACC_PRECISION`, which also clears the documented per-Seat remainders.


#### Fix review

The auditor closed the issue as not planned. No issue-specific change carrying the remainders forward was identified in the reviewed batch.

Issue #54

### I-01 | Informational | Acknowledged | Rounding remainder of every claimed pot stays locked in `GuildPayouts`

*Source issue #6*

#### Affected code

* `src/robinhood/guild/GuildPayouts.sol`, _claimToken(), rollover(), sync(), accounted

#### Description

`GuildPayouts._claimToken` rounds each Seat's share of a pot down, so the shares add up to slightly less than the pot:

```solidity
uint256 units = (pot[s][c][t] * w) / W;
```

For example, three equal Seats that share a pot of 10 units get 3 each, and 1 unit is left behind.

Only the claimed units are removed from `accounted`, so the leftover stays counted as owed for good. Nothing can release it:
- `rollover` only moves the pot of a cycle that no Seat qualified for.
- `sync` treats everything in `accounted` as still owed.
- There is no sweep function.

#### Impact

The leftover of every pot that does not divide evenly stays locked in `GuildPayouts` permanently. Each pot loses less than one base unit per eligible Seat, so the amount is dust, but it grows with every cycle, schedule and reward token. This happens in normal use, with no attacker.

#### Recommendation

Track how much of each pot has been claimed, and pay the last claim everything that is left in the pot.


#### Fix review

The team accepts the rounding dust to keep a special last-claimer path out of the payout logic.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-02 | Informational | Fixed | `rate` and the `RolledOver` event ignore a loss that is not booked yet

*Source issue #7*

#### Affected code

* `src/robinhood/guild/GuildPayouts.sol`, rate(), rollover(), claimable(), _pendingRate()

#### Description

`GuildPayouts.rate` returns the last booked rate. It ignores a token loss that has happened but that nobody has booked yet:

```solidity
function rate(address token) public view returns (uint256) {
    return WAD - _cut[token];
}
```

`rollover` uses the same value for the amount in its `RolledOver` event. `claimable` and the claims themselves use `_pendingRate` instead, which compares the ledger's balance with what it owes.

So between a loss and the next `sync` or claim of that token, `rate` and `RolledOver` report the old, higher value, while `claimable` and real claims use the lower one. For example, after 400 of 1,000 tokens are lost, `rate` still returns 1.0 while a claim pays at 0.6.

#### Impact

Front ends and indexers that read `rate` or `RolledOver` show members more than a claim will pay, and the two public views disagree. No tokens move because of this, and claims pay the correct amount. The wrong value lasts until anyone calls `sync` or claims that token.

#### Recommendation

Make `rate` and the `RolledOver` amount report the rate after any loss that is not booked yet, the same value `claimable` uses.


#### Fix review

The published rate and rollover event account for the observed balance shortfall before it is booked. Assessed against the merged change and the pinned remediation source.

PR #205 · Patch cb6ea8d · Merge 275059c

### I-03 | Informational | Fixed | `lastSalePrice` NatSpec says it holds the opening price, but the contract stores half

*Source issue #8*

#### Affected code

* `src/robinhood/guild/BranchAuction.sol`, lastSalePrice, activate()
* `src/robinhood/guild/GuildSeatAuction.sol`, lastSalePrice

#### Description

The NatSpec of `BranchAuction.lastSalePrice` says that before the first sale it holds "the published opening price". `activate` stores half of it:

```solidity
/// @notice Price of the most recent sale (or the published opening price before the first).
uint256 public lastSalePrice;
...
// Session 0 opens at the published price: store half so 2× lands exactly on it.
lastSalePrice = openingPrice / START_MULTIPLIER;
```

Storing half is intended, because each session opens at twice `lastSalePrice`. Only the comment is wrong. `GuildSeatAuction` documents the same variable correctly: "Price of the most recent sale, or half the published opening price before the first." (`GuildSeatAuction.sol:59`).

#### Impact

Until the first branch sale, a reader who takes the public `lastSalePrice()` getter as the opening price, as its comment says, is off by a factor of two. No funds are affected, because `buyBranch` charges the correct price.

#### Recommendation

Change the NatSpec to "Price of the most recent sale, or half the published opening price before the first", as `GuildSeatAuction` does.


#### Fix review

The BranchAuction NatSpec describes the stored half opening price before the first sale. This corrects the documented value. Assessed against the merged change and the pinned remediation source.

PR #190 · Patch 1e68343 · Merge 2ae83ac

### I-04 | Informational | Fixed | Fixed per-Seat cap lets one Seat buy every lot of a small window

*Source issue #9*

#### Affected code

* `src/robinhood/guild/DiscountWindow.sol`, MAX_LOTS_PER_NFT, openWindow(), buy()
* `OLYGuild-Whitepaper.md`, line 321

#### Description

`DiscountWindow.buy` caps each Seat at a fixed 5 lots per window, but `openWindow` offers fewer than 40 lots when the stock is short. In a window of 5 lots or fewer, one Seat can buy all of it. The NatSpec says the cap prevents that:

```solidity
/// @notice Lots one NFT may buy per window (250,000 OLY, an eighth of a launch window).
///         Fixed, so no single NFT can corner a month.
uint8 public constant MAX_LOTS_PER_NFT = 5;
```

A window this small can occur at the end of the stock, when 5 lots or fewer are left, or if the first window opens before the bridged stock has arrived.

The cap value itself matches the whitepaper, "5 lots per window (250,000 OLY, an eighth of the window)" (`OLYGuild-Whitepaper.md:321`). Only the reason given in the NatSpec is wrong.

#### Impact

In a window of 5 lots or fewer, the first Seat to buy can take every lot, and other Seats cannot buy in that window. At most 5 lots are involved (250,000 OLY, 0.25% of the stock), and no funds are lost.

#### Recommendation

Correct the NatSpec of `MAX_LOTS_PER_NFT` to say that one NFT can buy a whole window of 5 lots or fewer.


#### Fix review

The NatSpec now says a single Seat can buy out a window of five lots or fewer. This implements the recommended documentation clarification. Assessed against the merged change and the pinned remediation source.

PR #191 · Patch 116dd68 · Merge edbf782

### I-05 | Informational | Fixed | Post-deploy check skips the whitelist price, the payout genesis and two modules' start state

*Source issue #10*

#### Affected code

* `script/robinhood/DeployGuild.s.sol`, _check()
* `src/robinhood/guild/GuildMint.sol`, whitelistPrice
* `src/robinhood/guild/GuildPayouts.sol`, genesis
* `src/robinhood/guild/BranchAuction.sol`, activatedAt
* `src/robinhood/guild/DiscountWindow.sol`, paused, nextWindowStart

#### Description

`DeployGuild._check` is the script's final check of the deployed state, but it leaves out five values. It checks both public prices, all three floor prices and that the Seat Auction starts inactive, for example:

```solidity
require(GuildSeatAuction(d.guildSeatAuction).activatedAt() == 0, "Guild Seat Auction should start dormant");
require(GuildMint(d.sale).publicStartPrice() == PUBLIC_START_PRICE, "sale start price");
```

It does not check:
- `GuildMint.whitelistPrice`
- `GuildPayouts.genesis`, the start of the payout calendar (`_report` prints it, but nothing compares it with `payoutsGenesis`)
- `BranchAuction.activatedAt`, which should be 0
- `DiscountWindow.paused` and `nextWindowStart`, which should be false and 0.

A deployment with any of these wrong still passes. `whitelistPrice` and the payout `genesis` have no setter, so a wrong value there can only be fixed by an upgrade.

#### Impact

The check can report a deployment as correct when the whitelist price or the payout calendar is wrong, or when a module is not in its start state. On its own the gap has no security consequence. It needs a mistake in the deploy, which is what the check exists to catch.

#### Recommendation

Add a `require` to `_check` for each of the five values.


#### Fix review

The deployment assertions cover the whitelist price, payout genesis, dormant branch auction, and the unpaused, unscheduled Discount Window. Assessed against the merged change and the pinned remediation source.

PR #214 · Patch 394de42 · Merge 58a9ddb

### I-06 | Informational | Open | Post-deploy check runs against the local simulation, not against the chain

*Source issue #11*

#### Affected code

* `script/robinhood/DeployGuild.s.sol`, run(), _check()

#### Description

`DeployGuild.run` calls `_check` inside the deploy script, so the check reads Forge's local simulation and not the contracts that end up on chain:

```solidity
vm.startBroadcast(deployer);
d = _deploy(p, deployer);
_handOver(d, p.owner, deployer);
vm.stopBroadcast();

_check(d, p, deployer);
_report(d, p, deployer);
```

`forge script` first runs the whole script locally and only then sends the collected transactions. `_check` and `_report` run in that local pass.

The deploy sends about 30 transactions. If one of them fails on chain, or runs against different state, the chain no longer matches what `_check` saw. Nothing in the script reads the deployed contracts back from the chain.

#### Impact

The script can print a passing check and a hand-over report for a deployment that is incomplete or wrong on chain. On its own the gap has no security consequence. It needs a broadcast transaction to fail or to land against different state than the simulation.

#### Recommendation

Move `_check` into a separate script that takes the deployed addresses, and run it against the chain after the broadcast.


#### Fix review

The auditor closed the issue as not planned. PR #214 adds deployment assertions for issue #10, and the post-deploy check still runs inside the script simulation.

PR #214 · Patch 394de42 · Merge 58a9ddb

### I-07 | Informational | Fixed | Router NatSpec states the Seat-sale shift to Buy & Burn V1 as 16% of the vault's share

*Source issue #12*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, contract NatSpec, _split()
* `OLYGuild-Whitepaper.md`, lines 302-303

#### Description

The header of `GuildEthRouter` describes the Guild Seat Auction split wrongly. It says "16% of the vault's share goes to Buy & Burn V1 instead", but `_split` moves 16% of the whole sale:

```solidity
uint256 toV1 = (amount * (nftSale ? BUY_BURN_V1_BPS + NFT_SALE_V1_BPS : BUY_BURN_V1_BPS)) / BPS;
```

V1 gets 32% of a Seat sale and the vault gets 50%. Read literally, the header means 16% of the vault's 66%, which would leave the vault 55.44% and V1 26.56%.

The figures on the header's next line (50% vault, 32% V1) and the whitepaper's routing table match the code, so only the wording is wrong. The whitepaper sentence "ETH that buys a Guild Seat sends 16% more to Buy & Burn V1, taken from the vault's share" (`OLYGuild-Whitepaper.md:302-303`) is unclear in the same way.

#### Impact

A reader who takes the header literally expects the vault to get 55.44% of a Seat sale and V1 26.56%, while the code pays 50% and 32%.

#### Recommendation

Reword the header and the whitepaper sentence to say that 16 percentage points of the sale move from the vault to Buy & Burn V1.


#### Fix review

The router NatSpec and whitepaper describe the 16 percentage points of the Seat sale price routed from the vault to Buy & Burn V1. Assessed against the merged change and the pinned remediation source.

PR #197 · Patch 1111509 · Merge eb04e1a

### I-08 | Informational | Fixed | Zero-value calls emit Guild sale deposit events, even from `GuildMint`

*Source issue #13*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, depositFounding(), depositNftSale()
* `src/robinhood/guild/GuildMint.sol`, mintPublic()

#### Description

`GuildEthRouter.depositFounding` and `depositNftSale` emit their sale event for any value, zero included:

```solidity
function depositNftSale() external payable nonReentrant {
    emit NftSaleDeposit(msg.sender, msg.value);
    _split(msg.value, true, true);
}
```

So a call with no ETH emits `FoundingDeposit` or `NftSaleDeposit` when no Seat was sold. An event from a third party names that caller as the sender, so a reader can filter it out.

A filter on the sender does not help against the real sale contract. While the public sale is open, `GuildMint.mintPublic` accepts a quantity of 0. It mints nothing and still calls `depositFounding` with 0 ETH, so the event comes from the `GuildMint` address.

#### Impact

Indexers that count sales from these events count sales that never happened, even when they filter by the `GuildMint` sender. The amount in such an event is zero, so proceeds totals stay correct. The caller pays only gas.

#### Recommendation

Revert in `depositFounding` and `depositNftSale` when `msg.value` is zero.


#### Fix review

Both sale deposit entry points reject zero value before emitting a deposit event. Assessed against the merged change and the pinned remediation source.

PR #198 · Patch aef4a9d · Merge 2350ed4

### I-09 | Informational | Fixed | `distributable()` reports ETH that is still being split as unsplit

*Source issue #14*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, distributable(), _split()

#### Description

`GuildEthRouter.distributable` reports too much while a payment is being split. Its NatSpec says it only counts ETH that was forced into the contract:

```solidity
/// @notice ETH held here that was never split: only ETH forced in without a call.
function distributable() public view returns (uint256) {
    return address(this).balance - totalPending - genesisOwed;
}
```

`_split` sends the vault, V1 and V2 shares one after another, and each send runs the destination's code. While the vault's code runs, the V1 and V2 shares are still in the router, and the view counts them as unsplit ETH. For a 1 ETH branch payment that is 0.32 ETH, which the router sends on moments later.

#### Impact

A destination or integrator that reads `distributable()` during a split sees ETH that already belongs to V1 and V2 as free ETH, and may act on a wrong number. Only code that runs inside a destination's `receive` is affected.

#### Recommendation

State in the NatSpec of `distributable` that the value is not reliable while a split is in progress.


#### Fix review

The NatSpec qualifies the distributable ETH view during an active split, as recommended. Assessed against the merged change and the pinned remediation source.

PR #199 · Patch 8d5cc33 · Merge 91ee7ab

### I-10 | Informational | Fixed | `GenesisWithdrawn` can name the new genesis as the recipient of ETH paid to the old one

*Source issue #15*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, withdrawGenesis(), setGenesis()

#### Description

`GuildEthRouter.withdrawGenesis` can log the wrong recipient. It sends the ETH to `genesis`, then reads `genesis` again for the event:

```solidity
genesisOwed = 0;
Address.sendValue(payable(genesis), amount);
emit GenesisWithdrawn(genesis, amount);
```

The send runs the genesis address's code. `setGenesis` has no reentrancy lock, so a genesis contract can call it while it receives the ETH. The event then names the new genesis, although the old one received the ETH.

#### Impact

Accounting or monitoring that relies on `GenesisWithdrawn` credits the withdrawal to an address that received nothing. This needs a genesis contract that changes the genesis address while it receives ETH from the router. A genesis wallet without code cannot trigger it.

#### Recommendation

Read `genesis` into a local variable before the send and use it for both the send and the event.


#### Fix review

The withdrawal uses the same cached genesis address for the transfer and the event. Assessed against the merged change and the pinned remediation source.

PR #200 · Patch 5d9799f · Merge 01f21ba

### I-11 | Informational | Partly fixed | `bridgeToGuild` drops the retryable ticket number the bridge returns

*Source issue #16*

#### Affected code

* `src/OLYAuction.sol`, bridgeToGuild()
* `src/interfaces/IOLYAuction.sol`, BridgedToGuild
* `src/interfaces/external/IArbBridge.sol`, outboundTransferCustomRefund()
* `script/ethereum/UpgradeOLYAuctionGuildBridge.s.sol`, script header

#### Description

`OLYAuction.bridgeToGuild` ignores the value that the gateway router's `outboundTransferCustomRefund` returns. That value is the number of the retryable ticket that carries the deposit to Robinhood Chain:

```solidity
RH_GATEWAY_ROUTER.outboundTransferCustomRefund{value: msg.value}(
    address(oly), msg.sender, to, amount, maxGas, gasPriceBid, abi.encode(maxSubmissionCost, bytes(""))
);
...
emit BridgedToGuild(to, amount, bridged);
```

The `BridgedToGuild` event carries only the recipient, the amount and the running total, and nothing is stored.

The number matters when a deposit fails to run on Robinhood Chain, for example when the L2 base fee is above the gas bid. The only recovery is to redeem that ticket within 7 days. The upgrade script warns: "A ticket that expires leaves the OLY locked in the gateway escrow for good" (`UpgradeOLYAuctionGuildBridge.s.sol:37-39`). The auction does not log the number, so the operator has to find and decode the gateway's or the Inbox's log from the bridge transaction.

#### Impact

If a deposit fails, the auction's own event for its largest transfers, 300M and 100M OLY, does not show which ticket to redeem. The operator has to read the number from another contract's log, with 7 days before the ticket expires and the OLY stays locked in the gateway escrow.

#### Recommendation

Decode the router's return value and add it to the `BridgedToGuild` event.


#### Fix review

The owner-run bridge script logs the predicted ticket sequence number. The auction contract still exposes no ticket number in its return value or event. Assessed against the merged change and the pinned remediation source.

PR #171 · Patch 8bdeba1 · Merge 6f0b897

### I-12 | Informational | Acknowledged | `setTaxRouter` and `setLaunchManager` accept the auction's own address

*Source issue #27*

#### Affected code

* `src/OLYAuction.sol`, setTaxRouter(), setLaunchManager(), deposit(), initializeFirstCycle()
* `src/LaunchManager.sol`, processUnmintedTokens()

#### Description

`OLYAuction.setTaxRouter` and `setLaunchManager` reject only `address(0)`, so the owner can set either one to the auction's own address:

```solidity
if (_taxRouter == address(0)) revert OLYAuction__ZeroAddress();
...
if (_launchManager == address(0)) revert OLYAuction__ZeroAddress();
```

Each case breaks a flow:

- **`taxRouter` set to the auction.** `deposit` forwards every bid to `taxRouter`. The auction cannot receive ETH, so every bid reverts while the round still shows as open.
- **`launchManager` set to the auction.** Only `launchManager` may call `initializeFirstCycle`. `LaunchManager.processUnmintedTokens` calls it while handing over the auction pool, so that whole call reverts, including the burn of unsold mint-phase OLY.

#### Impact

A wrong tax router closes a running round to every bidder until the owner resets it, and the bidders already in share its OLY at a lower price. A wrong launch manager blocks the hand-off of the 1B auction pool until it is reset. No funds are lost, and the owner repairs either case with one call. This needs the owner to pass the auction's own address by mistake. The launch-manager case matters only before the first cycle is initialized, because `launchManager` is not used after that. The deployment plan retires the auction with no round run, so this matters only if a round runs first.

#### Recommendation

In both setters, revert when the new address is `address(this)`.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-13 | Informational | Acknowledged | Releasing a zero-bid round keeps its `olyDistributedPerCycle` figure and emits no event

*Source issue #28*

#### Affected code

* `src/OLYAuction.sol`, _releaseUnreservedTokensFromFailedAuctions(), releaseAbandonedReserves(), startDistribution(), retire(), olyDistributedPerCycle
* `src/interfaces/IOLYAuction.sol`, AbandonedReservesReleased

#### Description

`OLYAuction._releaseUnreservedTokensFromFailedAuctions` frees the OLY of a round that got no bids by lowering `totalReservedTokens`. It leaves `olyDistributedPerCycle` for that round unchanged and emits no event:

```solidity
if (totalEth == 0 && distributed > 0) {
    totalReservedTokens -= distributed;
}
```

The sibling path `releaseAbandonedReserves` does both: it zeroes the round's figure and emits `AbandonedReservesReleased`. The helper runs from `startDistribution` and from `retire`.

Nothing on chain reads the stale figure, and `totalReservedTokens` stays correct. Only off-chain readers are affected: the per-round getter still reports the released round's OLY, and no event tells an indexer that the round was released.

#### Impact

Buyers are paid in full and on-chain accounting is correct. An indexer or dashboard that rebuilds reserves from the per-round figures or from `AbandonedReservesReleased` events over-counts by every released zero-bid round. This happens each time a zero-bid round is followed by `startDistribution` or `retire`. The deployment plan retires the auction with no round run, so this matters only if a round runs first.

#### Recommendation

In `_releaseUnreservedTokensFromFailedAuctions`, set `olyDistributedPerCycle[currentCycle]` to 0 and emit `AbandonedReservesReleased`.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-14 | Informational | Acknowledged | Zero-bid round stays counted as reserved until the next round or `retire`

*Source issue #29*

#### Affected code

* `src/OLYAuction.sol`, skipCycle(), releaseAbandonedReserves(), _releaseUnreservedTokensFromFailedAuctions(), startDistribution(), retire(), totalReservedTokens

#### Description

`OLYAuction.skipCycle` and `releaseAbandonedReserves` do not release a round that ended with no bids. Its OLY stays in `totalReservedTokens`, which the code comment describes as "distributed but not yet claimed". Nobody can claim a round without bids, so this OLY is not owed to anyone.

The only release is `_releaseUnreservedTokensFromFailedAuctions`, which runs from the next `startDistribution` and from `retire`. The two other paths skip it:

- `skipCycle` only moves the cycle clock, so each skip keeps the stale figure for another 368 days.
- `releaseAbandonedReserves` returns early for a round without bids, even after the 730-day grace period.

```solidity
// A cycle nobody bid in is released when the next one starts (or on retire), not here
if (totalEthDeposited[cycle] == 0) return;
```

#### Impact

Until the next `startDistribution` or `retire`, `totalReservedTokens` reports the zero-bid round's OLY as owed to buyers, so the free pool looks smaller than it is. A dashboard or supply figure can be wrong during that time. No funds are lost and no function is blocked. This needs a round with no bids, and it lasts longer when the owner skips cycles. The deployment plan retires the auction with no round run, so this matters only if a round runs first.

#### Recommendation

Change the comment on `totalReservedTokens` to say that a round with no bids stays counted until the next `startDistribution` or `retire`.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-15 | Informational | Acknowledged | `getClaimableAmount` shows a share that is not final while a round is open

*Source issue #30*

#### Affected code

* `src/OLYAuction.sol`, getClaimableAmount(), claim(), deposit()

#### Description

`OLYAuction.getClaimableAmount` returns a bidder's share of a round while the round is still open. Its NatSpec calls the value "Claimable OLY amount" (`OLYAuction.sol:401`), but during an open round it is neither claimable nor final:

- `claim` reverts for the current round until the round ends. The view has no such check.
- Every new `deposit` raises the round's total ETH, so the share falls as other bidders join.

A sole bidder sees the whole round's OLY as their share, and the number shrinks with each later bid. After the round ends, the total stops changing and the view equals what `claim` pays.

#### Impact

No funds are at risk. Only an off-chain reader that shows the view during a round as a final or claimable amount is affected: it can show bidders more OLY than they will receive. The deployment plan retires the auction with no round run, so this matters only if a round runs first.

#### Recommendation

State in the NatSpec of `getClaimableAmount` that for the current round the value changes until the round ends and cannot be claimed before then.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-16 | Informational | Acknowledged | `TokensReceived` is declared in `IOLYAuction` but never emitted

*Source issue #31*

#### Affected code

* `src/interfaces/IOLYAuction.sol`, TokensReceived, FirstCycleInitialized
* `src/OLYAuction.sol`, initializeFirstCycle()
* `src/LaunchManager.sol`, processUnmintedTokens()
* `script/export-abis.mjs`, OLYAuction target

#### Description

`IOLYAuction.TokensReceived` is declared and `OLYAuction` inherits it, but no code emits it.

The auction's pool is funded when `LaunchManager.processUnmintedTokens` sends the OLY with a plain transfer and then calls `initializeFirstCycle`. That function reads the balance but emits only `FirstCycleInitialized`, which carries two timestamps and no amount. A later transfer of OLY to the auction emits no `OLYAuction` event at all.

The `OLYAuction` ABI is exported to the front end and the indexer (`export-abis.mjs:36`), so both receive an event that never fires.

#### Impact

An indexer or front end that listens for `TokensReceived` to learn the pool size never gets it. It has to read the balance or decode OLY `Transfer` logs instead. Nothing on chain is affected.

#### Recommendation

Remove the unused `TokensReceived` event from `IOLYAuction`.


#### Fix review

The team retains the event declaration for compatibility with its L1 indexer.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-17 | Informational | Acknowledged | `getUserDeposit` returns 0 after a claim, against its NatSpec

*Source issue #32*

#### Affected code

* `src/OLYAuction.sol`, getUserDeposit(), claim(), userDeposits
* `script/export-abis.mjs`, OLYAuction target

#### Description

`OLYAuction.getUserDeposit` returns 0 for a buyer who has claimed, although its NatSpec says it returns "ETH deposited by user" (`OLYAuction.sol:387`).

The cause is that `claim` uses the same `userDeposits` slot as its "already claimed" marker and sets it to 0:

```solidity
userDeposits[msg.sender][cycle] = 0;
```

After a claim, the view and the public `userDeposits` getter no longer show the bid, and the per-user values stop adding up to `totalEthDeposited[cycle]`. The marker itself works: a second claim reverts.

#### Impact

Nothing on chain is affected. The `OLYAuction` ABI is exported to the front end and the indexer (`export-abis.mjs:36`), and a reader that calls `getUserDeposit` after a claim gets 0 instead of the bid. The deployment plan retires the auction with no round run, so this matters only if a round runs first.

#### Recommendation

Correct the NatSpec of `getUserDeposit` to say it returns the ETH deposited and not yet claimed, and 0 after `claim`.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-18 | Informational | Acknowledged | `CycleSkipped` logs the last round that ran, not the period that was skipped

*Source issue #33*

#### Affected code

* `src/OLYAuction.sol`, skipCycle(), startDistribution()
* `src/interfaces/IOLYAuction.sol`, CycleSkipped

#### Description

`OLYAuction.skipCycle` emits `CycleSkipped(currentCycle, nextCycleTimestamp)`. `currentCycle` is the number of the last round that ran. Only `startDistribution` raises it, and `skipCycle` leaves it unchanged:

```solidity
nextCycleTimestamp = uint40(block.timestamp + CYCLE_DURATION);
emit CycleSkipped(currentCycle, nextCycleTimestamp);
```

The period being skipped would have been round `currentCycle + 1`. The event's `cycle` field (`IOLYAuction.sol:11`) instead names a round that already ran, or 0 before the first round. Two skips in a row log the same number.

#### Impact

An indexer or dashboard that reads `cycle` as the skipped round shows a round that ran as skipped, and separate skips share one number. This happens on every `skipCycle` call. The deployment plan retires the auction, and `skipCycle` reverts after that, so this matters only if the owner skips a cycle first.

#### Recommendation

Rename the event's `cycle` field to `lastCycle`, so readers know it holds the last round that ran.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-19 | Informational | Fixed | An odd opening price starts the Seat and branch auctions 1 wei below the published price

*Source issue #34*

#### Affected code

* `src/robinhood/guild/GuildSeatAuction.sol`, activate(), currentPrice()
* `src/robinhood/guild/BranchAuction.sol`, activate(), _rollSession()

#### Description

`GuildSeatAuction.activate` and `BranchAuction.activate` both store half of the opening price, and the price is later doubled again:

```solidity
// Store half so 2× lands exactly on the published price.
lastSalePrice = openingPrice / START_MULTIPLIER;
```

The comment holds only for an even opening price. For an odd one the division rounds down, so doubling gives `openingPrice - 1`:

- **Seat auction.** `currentPrice` starts the first day at `openingPrice - 1`.
- **Branch auction.** Session 0 uses the exact opening price, which is stored separately. If it sells nothing, `_rollSession` opens session 1 at `lastSalePrice * 2`, which is `openingPrice - 1`.

#### Impact

The first Seat can sell 1 wei below the published price, and the branch auction's second session can open 1 wei below it. This needs the owner to activate with a price that is odd in wei, and for branches also a first day without sales. Every price stated in gwei or larger units is even.

#### Recommendation

In both `activate` functions, revert when `openingPrice` is odd.


#### Fix review

The Seat auction enforces an even opening price. PR #168 preserves the exact published opening for branch auctions. Assessed against the merged change and the pinned remediation source.

PR #196 · Patch b270ac1 · Merge 90033da · PR #168 · Patch 79c87fb · Merge 69d5fdf

### I-20 | Informational | Acknowledged | A Seat held by a contract that cannot receive ETH can never claim its ETH payouts

*Source issue #35*

#### Affected code

* `src/robinhood/guild/GuildPayouts.sol`, claim(), claimMany(), _payee(), _claimToken()
* `src/robinhood/guild/OLYGuild.sol`, _update()

#### Description

`GuildPayouts.claim` and `claimMany` always pay the Seat's payee. The caller must be that payee and cannot name another recipient:

```solidity
function _payee(uint256 nftId) internal view returns (address payee) {
    payee = guild.payeeOf(nftId);
    if (msg.sender != payee) revert GuildPayouts__NotPayee();
}
```

`_claimToken` sends ETH with `Address.sendValue`, which reverts when the payee cannot receive ETH. A Seat held by a contract with no payable `receive` can therefore never claim its ETH payouts. Seats are soulbound (`OLYGuild._update` reverts every transfer), so the payee can never change, and the ledger has no other way to release that ETH.

Standard smart accounts have a payable `receive` and are not affected.

#### Impact

The Seat permanently loses its ETH share of every cycle it qualifies for. Other Seats are paid in full, and the same Seat can still claim its ERC-20 payouts. This needs a custom holder contract with no way to receive ETH, which the holder chooses when buying.

#### Recommendation

Add a `to` argument to `claim` and `claimMany`, so the payee can choose the address that receives the payout.


#### Fix review

The team expects supported contract wallets to accept ETH and chose to keep the current claim API.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-21 | Informational | Acknowledged | Hard-coded gateway check can block `bridgeToGuild` and `retire` until an upgrade

*Source issue #36*

#### Affected code

* `src/OLYAuction.sol`, RH_GATEWAY_ROUTER, bridgeToGuild(), retire()
* `src/libs/StakingRewardsLib.sol`, RH_BRIDGE_GATEWAY, inflationBaseSupply()

#### Description

`OLYAuction.bridgeToGuild` reverts unless Robinhood Chain's gateway router on Ethereum reports one hard-coded address as OLY's gateway:

```solidity
address gateway = RH_GATEWAY_ROUTER.getGateway(address(oly));
if (gateway != StakingRewardsLib.RH_BRIDGE_GATEWAY) revert OLYAuction__UnexpectedGateway();
```

Both the router (`RH_GATEWAY_ROUTER`) and the expected gateway (`RH_BRIDGE_GATEWAY`) are constants, and `OLYAuction` has no setter for either. The router is an external contract of Robinhood Chain's bridge. If its owner points OLY to a new gateway before the full 400M OLY is bridged, every later `bridgeToGuild` call reverts. `retire` reverts too, because it requires the full amount to be bridged first.

The check itself is intended: bridged OLY must go through the escrow that the inflation base leaves out. The gap is that the contract cannot follow a gateway change without an upgrade.

#### Impact

While the gateway differs from the constant, the Guild cannot receive its 300M OLY issuance budget, the discount window cannot receive its 100M OLY stock, and `retire` cannot burn the rest of the pool. No funds are lost: the OLY waits in `OLYAuction` until the owner ships an upgrade. This needs the router's owner to change OLY's gateway before both amounts are bridged. The deployment plan bridges the 300M right after the upgrade and the 100M at a later launch step.

#### Recommendation

Bridge both amounts right after the upgrade instead of leaving the 100M for a later launch step. This keeps the time in which a gateway change can block the bridge as short as possible.


#### Fix review

The team documents the dependency on the pinned gateway and the staking vault’s treatment of the bridge escrow.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-22 | Informational | Acknowledged | `OLYAuction` cannot burn or move OLY that reaches it after `retire`

*Source issue #37*

#### Affected code

* `src/OLYAuction.sol`, retire(), startDistribution(), skipCycle(), bridgeToGuild(), releaseAbandonedReserves()
* `src/OLY.sol`, _update(), setTransferTaxReceiverOverride()

#### Description

`OLYAuction.retire` burns the pool's free OLY once and can never run again. OLY that reaches the contract afterwards has no way out:

```solidity
if (retired) revert OLYAuction__Retired();
...
uint256 burned = oly.balanceOf(address(this)) - totalReservedTokens;
if (burned != 0) oly.burn(burned);
```

OLY can still arrive after `retire` in two ways:

- Any holder can transfer OLY to the contract.
- The OLY owner can name it as a transfer-tax receiver with `setTransferTaxReceiverOverride`, and `OLY._update` then sends the tax there.

No function can use that balance. `retire`, `startDistribution` and `skipCycle` are closed after `retire`. `bridgeToGuild` is at its cap. `releaseAbandonedReserves` frees only the leftover of an existing round.

#### Impact

OLY that reaches the retired contract stays there, and in `OLY.totalSupply()`, until the owner upgrades the proxy, so supply figures include it. Past buyers can still claim in full. This needs a holder to send OLY there by mistake, or the OLY owner to name the contract as a tax receiver, which no deployment script does.

#### Recommendation

Add an owner function that requires `retired` and burns `oly.balanceOf(address(this)) - totalReservedTokens`.


#### Fix review

The team expects no post-retirement transfers to the auction and would handle an unexpected balance through an upgrade.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-23 | Informational | Fixed | Printed bridge call reverts once the L1 base fee has more than tripled

*Source issue #38*

#### Affected code

* `script/ethereum/UpgradeOLYAuctionGuildBridge.s.sol`, bridge()
* `src/OLYAuction.sol`, bridgeToGuild()

#### Description

When the runner is not the auction owner, `UpgradeOLYAuctionGuildBridge.bridge` prints a ready-made call for the owner to send later. The call carries a fixed submission cost: three times the fee at the base fee of the block the script ran on.

```solidity
// Margin for the L1 base fee rising before inclusion; the excess is refunded
uint256 submission = 3 * INBOX.calculateRetryableSubmissionFee(deposit.length, block.basefee);
uint256 value = submission + MAX_GAS * GAS_PRICE_BID;
```

The owner cannot adjust the figure when sending:

- `OLYAuction.bridgeToGuild` accepts only the exact ETH value that matches the printed figures, so the owner cannot add margin.
- The Arbitrum Inbox works out the fee again from the base fee of the block that includes the owner's call, and reverts if the printed cost is lower.

So the printed call stops working once the Ethereum base fee is more than three times what it was when the script ran. The 3x margin is enough for a quick broadcast by the same key. It is not enough for a call that waits, for example in a timelock. The script also does not print the base fee it used.

#### Impact

The owner's bridge call reverts and must be generated and sent again. That delays the Guild's 300M OLY and the start of issuance, by another full timelock delay if the owner is a timelock. No funds are lost. This needs a runner other than the owner and a base fee that more than triples before the call is sent. The live owner is an EOA.

#### Recommendation

On the printed path, size the submission cost with a much larger margin than 3x, such as 10x. The excess is refunded on Robinhood Chain.


#### Fix review

The script uses the recommended 10× margin for printed bridge calls and logs the base fee and submission cost. Its protection remains bounded by the chosen margin. Assessed against the merged change and the pinned remediation source.

PR #215 · Patch c2582d7 · Merge 13ebb7e

### I-24 | Informational | Fixed | Bridge upgrade script does not check that the Guild's 400M is still unreserved

*Source issue #39*

#### Affected code

* `script/ethereum/UpgradeOLYAuctionGuildBridge.s.sol`, run(), bridge()
* `src/OLYAuction.sol`, startDistribution(), bridgeToGuild()
* `DEPLOYMENTS.md`, pool state

#### Description

`UpgradeOLYAuctionGuildBridge.run` upgrades `OLYAuction` and then checks only that nothing is bridged yet, that the pool is not retired, and that the allocation constant is 400M. It does not check that the pool still has 400M OLY free for the Guild:

```solidity
require(
    AUCTION.bridgedToGuild() == 0 && !AUCTION.retired() && AUCTION.GUILD_ALLOCATION() == 400_000_000e18,
    "upgrade"
);
```

Only the new code keeps the Guild's share out of an auction round, in `startDistribution`. The deployed code does not, so a round started on it before the upgrade can reserve the whole pool for bidders. `bridgeToGuild` never takes reserved OLY. After such a round the upgrade still passes its checks, but the `bridge` step that follows reverts.

#### Impact

The script reports success although the pool can no longer fund the Guild. The script itself moves no OLY: the owner's own round on the old code sells it, so a check would only stop the upgrade earlier. This needs the trusted owner to start a round of more than 60% of the pool on the old code before upgrading. That is possible only from 2027-10-15, and `DEPLOYMENTS.md:169` plans the upgrade while the pool has "no round run yet".

#### Recommendation

In `run`, also require that the pool's OLY balance minus `totalReservedTokens()` is at least `GUILD_ALLOCATION`.


#### Fix review

Before upgrading, the bridge script requires 400 million unreserved OLY in the auction. Assessed against the merged change and the pinned remediation source.

PR #216 · Patch 166da0f · Merge 5e396c7

### I-25 | Informational | Fixed | Bridge script prints owner calls that can only revert

*Source issue #40*

#### Affected code

* `script/ethereum/UpgradeOLYAuctionGuildBridge.s.sol`, setRecipients(), bridge(), retire()
* `src/OLYAuction.sol`, setGuildRecipients(), bridgeToGuild(), retire()

#### Description

When the runner is not the auction owner, `UpgradeOLYAuctionGuildBridge.bridge`, `setRecipients` and `retire` print a call for the owner to send. They run only a few checks first and never simulate the call, so they can print a call that is sure to revert.

`OLYAuction` enforces rules that the script does not check:

- **`bridge`:** the per-recipient cap, the unreserved balance and the gateway.
- **`setRecipients`:** that the two addresses differ and that the recipients are not locked yet.
- **`retire`:** that the pool is not already retired and that no round is active.

When the owner runs the script, it calls the auction directly, so a bad call fails on the spot. Only the printed path has no such check.

#### Impact

A bad input, or a step run at the wrong time, gives the owner a call that reverts. It costs the gas of one failed transaction, and no OLY or ETH moves. If the owner is later a timelock, the failed call can also delay the real step by one timelock delay. The live owner is an EOA, which uses the owner path.

#### Recommendation

In each non-owner path, simulate the call with `vm.prank(owner)` before printing it, and refuse to print a call that reverts.


#### Fix review

The script simulates each printed owner call as the owner and stops if the call reverts. Assessed against the merged change and the pinned remediation source.

PR #217 · Patch 15aa2d5 · Merge ea47675

### I-26 | Informational | Fixed | `IPriceProvider` defines `sqrtPriceX96` as the inverse of the `slot0` value it says it matches

*Source issue #42*

#### Affected code

* `src/robinhood/interfaces/IPriceProvider.sol`, UNITS note, sqrtPriceX96()
* `src/robinhood/oracles/V3TwapPriceProvider.sol`, sqrtPriceX96()
* `src/robinhood/farm/libs/RHFarmKeeperLib.sol`, checkedSpotSqrtPriceX96()

#### Description

The UNITS note in `IPriceProvider` describes `sqrtPriceX96` in two ways that contradict each other:

```solidity
///      UNITS. `sqrtPriceX96` is the square root of the price of `currency1` in terms of
///      `currency0`, in RAW token units, scaled by 2^96 — the same quantity `slot0` returns.
```

"The price of `currency1` in terms of `currency0`" is how much `currency0` one `currency1` costs, so the words define sqrt(currency0 / currency1). The same sentence calls it "the same quantity `slot0` returns", but Uniswap documents `slot0().sqrtPriceX96` as sqrt(token1 / token0). The two halves describe reciprocal values.

Both providers in the repository follow `slot0`, so the code that exists is correct. The interface, though, is there to add new providers: it says a provider "can be swapped per pool without touching vault logic" and names a v4 hook oracle, a redemption-rate reader and a composite median as candidates (lines 26-28). A provider written from the words returns 2^192 / sqrtPriceX96. In our test, with a WETH/USDG pool at $3,000, `slot0` and `V3TwapPriceProvider.sqrtPriceX96` both return 1,446,548,906,592,862,476,135,767,266,518,372, while the value the wording defines is 4,339,363,644,587,371,378,270,008. Their product is exactly 2^192.

#### Impact

Nothing breaks with the providers in the repository. A provider built from the wording would make the keeper's liquidity paths, which check the live price through `checkedSpotSqrtPriceX96` and derive removal floors from it, revert for that farm, so liquidity could not be added or removed there until the owner registers a correct provider. The funds stay in the keeper, and the swap floors are unaffected because they read `rateX18`, which the interface defines without ambiguity. It takes a new provider written from the wording, a review that misses the inverted value, and the owner registering it.

#### Recommendation

Reword the note so both halves agree with `slot0`, for example: "`sqrtPriceX96` is sqrt(currency1 / currency0) in raw token units, scaled by 2^96, the same quantity `slot0` returns."


#### Fix review

The price provider NatSpec now describes the same price orientation as the slot0 value. Assessed against the merged change and the pinned remediation source.

PR #218 · Patch c655e3c · Merge 0131d9b

### I-27 | Informational | Acknowledged | A founding airdrop during the sale can sell out the founding Seats and start epoch one early

*Source issue #49*

#### Affected code

* `src/robinhood/guild/GuildMint.sol`, airdrop()
* `src/robinhood/guild/OLYGuild.sol`, startIssuance(), mintNft()
* `script/robinhood/DeployGuild.s.sol`, line 253
* `OLYGuild-Whitepaper.md`, lines 94-96, lines 121-122

#### Description

The whitepaper says the owner may give free founding Seats to OG wallets "before the whitelist opens" (lines 121-122), and that epoch one starts at sell-out or seven days after the sale opens, with an owner who "can neither start it earlier nor hold it back" (lines 94-96). The deploy script's checklist repeats the order: "OG airdrop before the whitelist opens" (DeployGuild.s.sol:253).

`GuildMint.airdrop` has no time or phase check at all:

```solidity
function airdrop(address[] calldata to) external onlyOwner nonReentrant returns (uint256[] memory nftIds) {
    nftIds = new uint256[](to.length);
    for (uint256 i; i < to.length; ++i) {
        nftIds[i] = _mintOne(to[i], 0, false);
    }
}
```

`OLYGuild.mintNft` accepts these mints until epoch one or until 1,000 founding Seats exist, and free Seats count toward that 1,000 like sold ones. `startIssuance` only waits for the seven days while fewer than 1,000 Seats exist:

```solidity
uint256 minted = lastNftId;
if (minted == 0) revert OLYGuild__NoNfts();
if (minted < FOUNDING_NFTS) {
    // An NFT exists, so the sale is wired; it opens at its whitelist start
    uint256 opened = IGuildMintSchedule(guildMint).whitelistStart();
    if (opened == 0 || block.timestamp < opened + FOUNDING_PERIOD) revert OLYGuild__FoundingOpen();
}
```

So an airdrop made during the sale can fill the founding supply, and anyone can then start epoch one at once. Epoch one also closes the Guild Mint, so the rest of the whitelist phase and the whole public phase never happen.

In our test, 400 whitelisted wallets mint on whitelist day one and the owner airdrops the other 600 Seats to 200 wallets, three each. `startIssuance` then succeeds two hours after the whitelist opened, instead of seven days. The 401st whitelisted wallet's `mintWhitelist` reverts with `GuildMint__NotOpen`, and so does its `mintPublic` when the public phase would have started. Without the airdrop, the same `startIssuance` call reverts with `OLYGuild__FoundingOpen`.

#### Impact

Whitelisted wallets that have not minted yet lose their 0.15 ETH Seat, the public phase the whitepaper promises never runs, and epoch one starts at a time the owner chose, which the whitepaper says the owner cannot do. No ETH or OLY is lost. It takes the trusted owner calling `airdrop` during the sale with enough receivers to reach 1,000 Seats, for example a late OG batch, against the documented order. The owner could hand out the same number of free Seats before the sale, so the dilution itself is not new. The missing gate breaks the seven-day sale and the promise that the owner cannot move epoch one.

#### Recommendation

In `airdrop`, require `whitelistStart == 0 || block.timestamp < whitelistStart`, so free Seats can only be given before the sale opens.


#### Fix review

The team keeps airdrops available until epoch one. The updated whitepaper and launch documentation explain that airdrops during the sale count toward sell-out and can advance epoch one.

PR #219 · Patch 9be596a · Merge 02daa65

### I-28 | Informational | Open | Detailed whitepaper still says the farms hold full-range positions

*Source issue #55*

#### Affected code

* `Whitepaper-Detailed.md`, line 537, line 544
* `script/ethereum/L1FarmTickRanges.sol`, rangeOf()
* `script/ethereum/UpgradeFarmKeeperTickRangeMigration.s.sol`, run()
* `src/libs/FarmKeeperTickRangeLib.sol`, resolveRange()

#### Description

Section 7.3 of the detailed whitepaper still describes both farm types as full range (`Whitepaper-Detailed.md:534-544`):

```
**V3 Farms:**

- Uses NFT position manager
- Full-range liquidity positions
- Requires WETH for ETH pairs
- Collects fees via `collect()`

**V4 Farms:**

- Uses new position manager
- Full-range liquidity positions
```

That is no longer true. The tick-range migration (`run`) moved every L1 farm to a bounded range from `L1FarmTickRanges.rangeOf`, and every later deposit adds liquidity at that stored range. The keeper now refuses a full range outright (`resolveRange`):

```solidity
/// @notice The range to use for `requested`: the default when it is (0, 0), else `requested`.
///         Either way it must be spacing-aligned, strictly inside the usable ticks (the extremes
///         are shared by every full-range position and cheap to fill) and contain the farm's
///         reference price, so the position is minted two-sided and earns fees.
```

So the bounded design is intended and the whitepaper is out of date. The difference matters to a reader: a full-range position holds both tokens and earns fees at any price, while a bounded one holds a single token and earns nothing once the price leaves its range.

In our test, on a mainnet fork after the migration, all nine live farms hold positions strictly inside the usable extremes. ETH/OLY, for example, sits at -164,800 to 252,400 where a full range would be -887,200 to 887,200, and it leaves its range if OLY falls about 1,007,453x against ETH. We then pushed the LINK/WETH pool to tick -204,540, one spacing below the farm's lower bound of -204,480. The keeper's position went from about 254 LINK and 1.30 WETH to about 500,612 LINK and 0 WETH, and two trades below the range paid it 0 fees in either token.

#### Impact

Stakers who receive the farms' fees, and anyone sizing the keeper's exposure, are told the positions always earn fees and always hold both tokens. A farm whose price leaves its range instead stops earning for stakers until the price returns or the owner moves the range with `migrateFarmTickRanges`, and the whitepaper mentions neither. This is a documentation mismatch only. No farm is near a bound today, the smallest room is the roughly 1,000,000x move on ETH/OLY, and leaving a range loses no principal.

#### Recommendation

Update section 7.3 to say that each farm holds a bounded range, that an out-of-range farm holds one token and earns no fees, and that the owner can move a range with `migrateFarmTickRanges`. Point to `L1FarmTickRanges.sol` for the current ranges rather than copying them, so the text does not go stale at the next re-range.


#### Fix review

The auditor closed the issue as not planned. The reviewed detailed whitepaper still describes full-range farm positions.

Issue #55

### I-29 | Informational | Fixed | Deploy script NatSpec says the first-window opening price is fixed at deploy, but the owner sets it at launch

*Source issue #56*

#### Affected code

* `script/robinhood/DeployGuild.s.sol`, contract NatSpec, FIRST_WINDOW_OPENING_PRICE, _validate(), _deploy(), launch step 5
* `src/robinhood/guild/DiscountWindow.sol`, scheduleFirstWindow()

#### Description

The header of the Guild deploy script presents every price as a deploy-time constant (`DeployGuild.s.sol:34-36`):

```solidity
///         NFTs are soulbound: there is no transfer switch and no seat market. The auction and
///         discount-window parameters are constants; the prices below are set here, once, and only
///         an upgrade can change them.
```

That is not true of `FIRST_WINDOW_OPENING_PRICE` (0.36 ETH). The script only compares it with the lot floor in `_validate` and prints it in launch step 5. `_deploy` initializes the discount window with the floor alone, so nothing on chain holds the published opening after the deploy. The owner sets it later, and can move it until the first window opens (`DiscountWindow.scheduleFirstWindow`):

```solidity
/// @notice Set (or move) the first window, until it opens.
/// @param openingPrice Published price per lot (ETH) the first window opens at.
function scheduleFirstWindow(uint256 start, uint256 openingPrice) external onlyOwner {
    if (windowId != 0 || start < block.timestamp || openingPrice < floorPrice) {
        revert DiscountWindow__InvalidParam();
    }
    nextWindowStart = start;
    windowStartPrice = openingPrice;
    emit FirstWindowScheduled(start, openingPrice);
}
```

In our test, `windowStartPrice` and `nextWindowStart` are both 0 right after the deploy. The owner then schedules 36 ETH, and then 0.12 ETH, and both calls succeed.

The contract's own NatSpec and the launch checklist both describe the opening as an owner launch step, so the code matches the rest of the documentation. The script header is the one place that says otherwise.

#### Impact

A reader of the deploy script is told the first-window price is fixed at deploy and only an upgrade can change it. In fact one owner transaction sets it at launch and further owner transactions can change it until the window opens. No ETH or OLY is lost, every buy carries a `maxPrice`, and only the trusted owner can set the value. What a wrong opening does to later windows, and the missing upper bound behind it, is already covered by #2. This issue is about the NatSpec only.

#### Recommendation

Reword the header NatSpec to say that the first window's opening price is set by the owner at launch through `scheduleFirstWindow`, and that `FIRST_WINDOW_OPENING_PRICE` is the value the launch checklist tells the owner to pass.


#### Fix review

The deploy script NatSpec distinguishes deployment-time floors from the first opening price configured at launch. Assessed against the merged change and the pinned remediation source.

PR #209 · Patch e95a795 · Merge 3cfc85d

### I-30 | Informational | Acknowledged | Migration script's empty-farm check passes a farm that minted nothing and rejects a valid dust farm

*Source issue #57*

#### Affected code

* `script/ethereum/UpgradeFarmKeeperTickRangeMigration.s.sol`, _checkFarm(), run()
* `src/libs/FarmKeeperV3Lib.sol`, addLiquidity()

#### Description

After the move, `_checkFarm` decides whether an empty farm is acceptable by looking only at the farm's old token id:

```solidity
// A farm with no position stays empty unless it held idle balances, which the move mints
if (farm.lp.liquidity == 0) {
    require(before.lp.tokenId == 0, "migrated farm holds no liquidity");
    return;
}
```

The comment says the outcome depends on the idle balances, but the check never reads them. That makes it wrong in both directions.

It accepts a farm that minted nothing. The V3 re-mint returns early when either side is zero (`FarmKeeperV3Lib.addLiquidity`):

```solidity
if (liquidityArgs.amount0 == 0 || liquidityArgs.amount1 == 0) {
    return (0, 0, 0);
}
```

A farm with no position that holds only one token therefore stays empty, its old token id is 0, and the check passes it. In our test the owner removes and re-enables the UNI/WETH farm and 1,000 UNI reach it through `addLiquidityTokens`. After the script runs, the farm still has token id 0, liquidity 0 and all 1,000 UNI idle, and the script prints "All farms migrated to their tick ranges."

It also rejects a valid dust outcome. When a farm's position is tiny, closing it rounds one side down to zero and the re-mint above is skipped, which the keeper accepts. The farm had a token id, so the require fails, and since it runs in forge's simulation, `run` reverts and broadcasts nothing for any farm. In our test the re-enabled USDC/WETH farm holds a position minted from 1 wei of USDC (token id 1,409,262, liquidity 24,376). `run()` reverts with "migrated farm holds no liquidity". The same `upgradeToAndCall` sent straight to the keeper succeeds and leaves that farm with liquidity 0 and 999,999,999 wei of WETH idle.

#### Impact

The migration has already run on the live keeper, so this matters only if the script is reused, for example to move ranges again. Both cases need the trusted owner to have re-enabled a farm that then receives one-sided tokens or a tiny first deposit. In the first case the operator is told a farm migrated while it holds no position. The tokens stay with the keeper and nothing is lost, but the farm earns no fees until it receives the other token and a deposit mints it. The second case fails safe: nothing is broadcast, no funds move, and the owner can remove or top up the dust farm or send the calls directly.

The script does not flag the 5% of the ETH/OLY farm that a V4 re-mint leaves idle either, but that share comes from the keeper's own `liquiditySlippage` cut rather than from this check, and anyone can put it back to work with `depositToFarm`.

#### Recommendation

Base the empty-farm branch on the idle balances left after the move, not on the old token id. If a farm ends with no liquidity and its idle balances are dust, log it as left empty and continue. If it still holds a material balance outside any position, stop or flag the farm, as the comment already intends.


#### Fix review

The team records that the migration already ran on mainnet and treats the script as a historical record.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-31 | Informational | Acknowledged | Farm migration script reports success from forge's simulation, not from the chain

*Source issue #58*

#### Affected code

* `script/ethereum/UpgradeFarmKeeperTickRangeMigration.s.sol`, run(), _checkFarm()

#### Description

`UpgradeFarmKeeperTickRangeMigration.run` runs all of its checks, and prints its success line, after `vm.stopBroadcast()`:

```solidity
vm.startBroadcast(owner);

FarmKeeper newImpl = new FarmKeeper();
console2.log("new impl         ", address(newImpl));

// A cap of 0 means "no cap" and already admits the deadline; widen only a real cap.
if (originalCap != 0 && originalCap < MIGRATION_WINDOW) FARM_KEEPER.setMaxDeadlineSeconds(MIGRATION_WINDOW);
UUPSUpgradeable(address(FARM_KEEPER))
    .upgradeToAndCall(
        address(newImpl), abi.encodeCall(IFarmKeeper.migrateFarmTickRanges, (ids, ranges, deadline))
    );
if (FARM_KEEPER.maxDeadlineSeconds() != originalCap) FARM_KEEPER.setMaxDeadlineSeconds(originalCap);

vm.stopBroadcast();

require(_implementation() == address(newImpl), "implementation not updated");
require(FARM_KEEPER.maxDeadlineSeconds() == originalCap, "deadline cap not restored");
require(FARM_KEEPER.farmViews().length == farms.length, "farm count changed");
for (uint256 i; i < farms.length; ++i) {
    _checkFarm(farms[i], ranges[i]);
}
console2.log("All farms migrated to their tick ranges.");
```

`forge script` executes the whole script locally first and only then sends the recorded transactions, so these requires and the success line describe the simulation, not the chain. Each broadcast call becomes its own transaction, and the upgrade can fail on chain where the simulation did not: it reverts with `FarmKeeper_Expired` if it lands more than an hour after the simulation, or with `FarmKeeperUniLib_SpotPriceOutOfRange` if a trade first moves a farm's pool outside its slippage band. The cap transactions around it are independent and still land. Nothing in the script reads the outcome back from the chain.

In our test the simulated script prints "All farms migrated to their tick ranges." with the new implementation at `0xFc2a…0647`. Replaying its transactions against the unchanged state, with the upgrade included after its deadline, the upgrade reverts with `FarmKeeper_Expired`, the keeper stays on implementation `0xA3Fe…5d61`, and all 9 farms keep their old positions.

This is the same pattern as #11, but in a different script with its own fix: #11 is `DeployGuild`'s `_check`, this is the farm migration.

#### Impact

The script's own log can say every farm migrated while nothing changed on chain. Forge itself still prints the failed transaction and exits with code 1, so the misleading line only matters to an operator or a CI wrapper that reads the line and ignores the exit status. No funds move and no farm position changes. The cost is the owner's gas for the reverted upgrade and a delayed migration, and only the trusted owner runs the script. The migration has already landed on the live keeper, so this applies to any reuse of the script.

#### Recommendation

Replace the success line in `run` with one that says the simulation passed, and add a second entry point that takes the new implementation address, reads the implementation slot, `maxDeadlineSeconds` and each farm's stored range from the chain after the broadcast, and reports success only when they match.


#### Fix review

The team records that the migration already ran on mainnet and treats the script as a historical record.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-32 | Informational | Fixed | Guild deploy never checks that the OLY token has 18 decimals

*Source issue #59*

#### Affected code

* `script/robinhood/DeployGuild.s.sol`, _validate()
* `src/robinhood/guild/OLYGuild.sol`, initialize(), startIssuance()
* `src/robinhood/guild/DiscountWindow.sol`, LOT_SIZE, initialize(), openWindow()
* `src/robinhood/guild/libs/GuildMath.sol`, ISSUANCE_BUDGET

#### Description

The Guild's OLY amounts are constants written in 18-decimal units, `DiscountWindow.LOT_SIZE` and `GuildMath.ISSUANCE_BUDGET`:

```solidity
uint256 public constant LOT_SIZE = 50_000e18;
```

```solidity
/// @notice Total OLY the Guild can ever issue.
uint256 internal constant ISSUANCE_BUDGET = 300_000_000e18;
```

The OLY address itself is an initializer argument of `OLYGuild` and `DiscountWindow`, and neither checks its `decimals()`. Nor does the deploy script. The only check `_validate` makes on the token is that the buy-and-burn reports the same one:

```solidity
require(IBuyNBurnOly(p.buyNBurn).oly() == p.oly, "buyNBurn burns another OLY");
```

With a 6-decimal token, the 300,000,000 tokens bridged to the Guild are 3e14 raw units against the 3e26 that `startIssuance` requires, and the 100,000,000 tokens in the discount window are less than one 5e22 lot, so `openWindow` finds no stock.

In our test a deploy with a 6-decimal token, paired with a buy-and-burn stand-in that reports the same token, passes `_validate` and `_check`. After a member buys an NFT, the founding period ends and the launch amounts are minted in, `startIssuance` reverts with `OLYGuild__BudgetNotFunded(300000000000000, 300000000000000000000000000)` and `openWindow` reverts with `DiscountWindow__InsufficientStock`. The same flow with an 18-decimal token starts issuance and opens a first window of 40 lots.

#### Impact

With a token of other decimals, the Guild never starts issuance and the discount window never opens. The branch auction and the Seat auction cannot be activated either, since both wait for epoch one, so founding members wait until the deployment is fixed. No OLY or ETH is lost. This is hardening against a deployer mistake: it needs the trusted deployer to get two addresses wrong at once, the OLY token and the buy-and-burn, because the documented buy-and-burn already rejects a different OLY. The bridged OLY on chain 4663 has 18 decimals. Every Guild contract stays upgradeable by the owner, so an upgrade repairs the state, and before the OLY is bridged a redeploy does too.

#### Recommendation

Add `require(IERC20Metadata(p.oly).decimals() == 18, "OLY must have 18 decimals")` to `_validate`. For deploys that do not go through the script, the same check can go in `OLYGuild.initialize` and `DiscountWindow.initialize`.


#### Fix review

The deployment script checks that OLY uses 18 decimals before deploying the Guild. Assessed against the merged change and the pinned remediation source.

PR #210 · Patch 03324d4 · Merge f09f0cc

### I-33 | Informational | Acknowledged | OLY below one lot sent straight to the discount window can never be sold or withdrawn

*Source issue #60*

#### Affected code

* `src/robinhood/guild/DiscountWindow.sol`, openWindow(), buy(), stock()
* `src/robinhood/guild/GuildUpgradeable.sol`, _authorizeUpgrade()

#### Description

The discount window only ever deals in whole 50,000-OLY lots. `openWindow` counts the stock with integer division and refuses to open on less than one lot:

```solidity
uint256 lots = LOTS_PER_WINDOW;
uint256 stockLots = oly.balanceOf(address(this)) / LOT_SIZE;
if (lots > stockLots) lots = stockLots;
if (lots == 0) revert DiscountWindow__InsufficientStock();
```

and the only way OLY leaves the contract is a lot sale in `buy`:

```solidity
uint256 amount = lots * LOT_SIZE;

// The Guild pulls the OLY itself when crediting the ledger.
oly.forceApprove(address(guild), amount);
guild.creditLedger(nftId, amount);
```

There is no sweep and no owner withdrawal. The protocol's own stock never leaves a remainder, because the bridged 100,000,000 OLY is exactly 2,000 lots and sells down to zero. But if someone transfers OLY straight to the window and the amount is not a multiple of 50,000 OLY, the part below one lot can never be sold or taken out, while `stock()` keeps reporting it.

In our test the window holds the bridged 100,000,000 OLY plus a stray 10,000 OLY. Fifty windows sell all 2,000 lots, after which `stock()` reports 10,000 OLY and `openWindow` reverts with `DiscountWindow__InsufficientStock`. Ten years later it still reverts, and the 10,000 OLY are still in the contract.

#### Impact

Whoever sends OLY to the window by mistake loses the part below one lot, at most just under 50,000 OLY, with no way to recover it through the current code. Nobody else is affected: the lots sold, their price and the OLY credited to members are the same with or without the stray tokens, and no contract reads `stock()`. No normal flow sends OLY to the window this way. The loss is not final while the owner keeps upgrades, since `_authorizeUpgrade` lets the owner upgrade the window to code that moves the remainder.

#### Recommendation

Document that OLY must not be sent to the window directly. If the remainder should not sit there forever, add a function that anyone can call while no window is open and `0 < balance < LOT_SIZE`, sending the remainder to the Guild's burn sink, and have `stock()` report whole lots only.


#### Fix review

The team documents that an upgrade would be needed to recover an accidental transfer below one lot.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-34 | Informational | Acknowledged | `OLYAuction` has no way to return forced ETH or other tokens sent to it

*Source issue #61*

#### Affected code

* `src/OLYAuction.sol`, deposit(), bridgeToGuild(), retire(), _authorizeUpgrade()

#### Description

`OLYAuction` only ever moves the ETH it receives in the same call. `deposit` forwards its own `msg.value` to the tax router:

```solidity
// Forward ETH to TaxRouter immediately
(bool success,) = payable(address(taxRouter)).call{value: msg.value}("");
if (!success) revert OLYAuction__TransferFailed();
```

and `bridgeToGuild` passes its own `msg.value` to the gateway router. Every token transfer, approval and burn in the contract targets `oly`. Nothing reads `address(this).balance` or the balance of any other token, and there is no rescue function.

The contract has no `receive` or `fallback`, so a plain ETH transfer is refused. ETH can still arrive without a call, through a contract that self-destructs with the auction as beneficiary, and an ERC-20 `transfer` to the auction needs no call into it at all. Either asset then sits in the auction with no function that can move it.

In our test, a sender forces 2 ETH into the auction and sends it 5,000 tokens of another ERC-20. We then run a full round with a deposit and a claim, both Guild bridges, `retire` and `releaseAbandonedReserves`. At the end the auction still holds the 2 ETH and the 5,000 tokens.

#### Impact

Someone who sends a non-OLY token to the auction by mistake, or forces ETH into it, cannot get it back through the current code. Only that sender loses, and only what they sent: the stray assets do not change what buyers receive, what the tax router or the Guild gets, or what `retire` burns. No contract in the repository sends ETH or a non-OLY token to the auction, so normal use never creates the situation. The loss is not final either: `_authorizeUpgrade` is `onlyOwner`, and the owner can upgrade the proxy to code that returns both assets.

#### Recommendation

Add an owner-only `rescueToken(address token, address to, uint256 amount)` that refuses `oly`, and an owner-only `rescueETH(address to)` that sends `address(this).balance`. The auction never holds ETH on purpose, so its whole balance is safe to sweep, and neither function needs new storage.


#### Fix review

The team retains the existing owner powers and would use an upgrade to recover an accidental transfer.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-35 | Informational | Fixed | Soulbound Seats give integrators no ERC-5192 lock signal

*Source issue #62*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, soulbound note, mintNft(), approve(), setApprovalForAll() and _update()
* `OLYGuild-Whitepaper.md`, lines 142-143

#### Description

Guild Seats are soulbound. The whitepaper says they "cannot be transferred, sold or approved to anyone" (`OLYGuild-Whitepaper.md:142-143`), and `OLYGuild` enforces exactly that:

```solidity
/// @notice NFTs are soulbound: nothing can be approved to move one.
function approve(address, uint256) public pure override {
    revert OLYGuild__Soulbound();
}

/// @notice NFTs are soulbound: nothing can be approved to move one.
function setApprovalForAll(address, bool) public pure override {
    revert OLYGuild__Soulbound();
}

/// @dev Soulbound: an NFT is only ever minted or burned.
function _update(address to, uint256 tokenId, address auth) internal override returns (address from) {
    from = _ownerOf(tokenId);
    if (from != address(0) && to != address(0)) revert OLYGuild__Soulbound();
    return super._update(to, tokenId, auth);
}
```

The lock is invisible on-chain, though. `OLYGuild` does not override `supportsInterface`, so the inherited OpenZeppelin answer covers only ERC-721, ERC-721 metadata and ERC-165. There is no `locked(uint256)` function, no `Locked` event at mint, and `supportsInterface(0xb45a3c0e)` returns `false`. ERC-5192 is the usual way a soulbound ERC-721 tells wallets and marketplaces that a token cannot move. The project documentation does not promise ERC-5192, so this is an integration gap rather than a broken spec: to anything that reads only ERC-165, a Seat looks like an ordinary transferable ERC-721.

In our test, `supportsInterface` returns `true` for `IERC721` and `false` for `IERC5192`, and a static call to `locked(id)` fails. `setApprovalForAll`, `approve`, `transferFrom` and `safeTransferFrom` each revert with `OLYGuild__Soulbound`, and the Seat stays with its holder.

#### Impact

A wallet or marketplace that relies on ERC-165 may offer transfer, approve or listing actions for a Seat. A holder who uses one sends a transaction that reverts and pays its gas. That is the whole cost: ownership and balances do not change, no listing can complete because approvals revert, and no funds or Seats are at risk. No contract in the repository reads `supportsInterface` on `OLYGuild`. We did not test how any particular wallet or marketplace reacts.

#### Recommendation

Implement ERC-5192: add `locked(uint256 tokenId)`, which checks that the token exists and returns `true`, emit `Locked(tokenId)` in `mintNft`, and override `supportsInterface` to also return `true` for `0xb45a3c0e`. Keep the `true` answers for `IERC721` and `IERC165`, which ERC-5192 requires. The change adds no storage.


#### Fix review

The Seat NFT exposes ERC-5192 in its interface support, lock query, and mint event. Assessed against the merged change and the pinned remediation source.

PR #208 · Patch 3870b23 · Merge 93a7731

### I-36 | Informational | Acknowledged | OLY sent straight to the Guild has no way out

*Source issue #63*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, startIssuance(), creditLedger(), retireBranch()
* `src/OLYAuction.sol`, bridgeToGuild() cap

#### Description

OLY leaves `OLYGuild` in exactly two lines, both at the end of `retireBranch`:

```solidity
if (burned != 0) oly.safeTransfer(burnSink, burned);
if (released != 0) oly.safeTransfer(msg.sender, released);
```

Both amounts come from what the Guild owes: `released` is a share of the retiring Seat's ledger, and `burned` is part of the fee on it, plus whatever was still releasing on the very last exit. A ledger only grows through issuance (capped at the 300,000,000 OLY budget), redistributed fees, or `creditLedger`, which pulls exactly the credited amount from the discount window.

OLY that reaches the Guild any other way, such as a direct ERC-20 transfer or a gateway deposit addressed to the Guild, ends up in the balance but in no ledger and no budget. `startIssuance` only checks `held >= required`, so it accepts the surplus, and nothing afterwards compares the balance with what the Guild owes. There is no sweep, so the surplus never leaves.

In our test, three one-branch Seats are live at epoch one and a holder sends 1,000 OLY straight to the Guild. The schedule runs for 8 years and 2 days, issuance reaches exactly 300,000,000 OLY, and the three ledgers hold exactly that. All three Seats retire, and the Guild still holds the 1,000 OLY. A new Seat bought later and held for a year receives 0. Seats are paid 280,160,000 OLY and 19,840,000 OLY are burned, the same amounts as without the transfer.

#### Impact

The only party that loses is whoever sent the stray OLY, 1,000 OLY in our test. Members, the burn sink and issuance are unaffected, nobody gains from the transfer, and no on-chain logic reads the stranded balance. No protocol flow creates the surplus: the only push of OLY into the Guild is `OLYAuction.bridgeToGuild`, which caps the Guild at exactly its 300,000,000 OLY. The OLY is also recoverable by a Guild upgrade, as long as the owner has not renounced upgrades.

#### Recommendation

Clear the surplus when the Guild empties. On the last exit after epoch one (`totalBranches == 0` and `epochOne != 0`), the Guild owes nothing but the unissued budget, so `retireBranch` can also burn `balance - (ISSUANCE_BUDGET - issuedAccounted) - released - burned`. The `epochOne != 0` guard keeps a partly bridged budget before epoch one from being burned. If that is not wanted, document that OLY sent straight to the Guild cannot be recovered.


#### Fix review

The team documents that an upgrade would be needed to recover OLY sent directly to the Guild.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-37 | Informational | Fixed | Splitter initializer accepts the same ledger twice, or the splitter itself

*Source issue #64*

#### Affected code

* `src/robinhood/guild/GuildRewardSplitter.sol`, initialize(), distribute()
* `script/robinhood/DeployGuild.s.sol`, stockPayouts check, splitter deployment, leg check
* `OLYGuild-Whitepaper.md`, line 216

#### Description

Vault rewards are meant to be split "50% to Guild Members and 50% to OLY stakers on Ethereum" (`OLYGuild-Whitepaper.md:216`). `GuildRewardSplitter.initialize` stores the two ledgers for good, and checks only that neither is zero:

```solidity
function initialize(address payable _guildPayouts, address payable _stakerPayouts, address _owner)
    external
    initializer
{
    if (_guildPayouts == address(0) || _stakerPayouts == address(0)) {
        revert GuildRewardSplitter__ZeroAddress();
    }
    __GuildUpgradeable_init(_owner);
    guildPayouts = _guildPayouts;
    stakerPayouts = _stakerPayouts;
}
```

It accepts the same address for both ledgers, and it accepts the splitter's own address as either one. There is no setter, so the values stay until the splitter is upgraded. `distribute` assumes two different recipients. With one ledger set twice, that ledger receives both halves. With the splitter as the stakers' ledger, the pre-sync calls the splitter's own `sync`, which runs `distribute` again from inside the first call, and the stakers' half either reverts the split or goes back into the splitter.

In our test, with 1,000 tokens harvested and `initialize` called directly: with the members' ledger passed twice, `GuildPayouts` receives and books all 1,000 and the real `StockPayouts` gets 0. With `StockPayouts` passed twice, the stakers get 1,000 and the members 0. With the splitter as its own stakers' ledger, the real `StockPayouts` gets 0 and the tokens end up between the members' ledger (750) and the splitter (250).

#### Impact

The in-scope deploy script cannot produce any of these values, so the planned deployment is not affected. `DeployGuild` always passes the `GuildPayouts` proxy it has just created as the members' ledger, requires the stakers' ledger to have code before anything is deployed (so it can be neither the new `GuildPayouts` nor the new splitter), and checks both legs afterwards. The gap matters only if the team deploys or redeploys the splitter by hand or with another script. In that case one side would lose its 50% of every harvest until the owner upgrades the splitter, and harvests already misrouted would stay where they went. An outside actor cannot set the values, because `initialize` runs inside the proxy constructor.

#### Recommendation

In `initialize`, require `_guildPayouts != _stakerPayouts`, and require that neither equals `address(this)`.


#### Fix review

The splitter initializer rejects duplicate ledger addresses and the splitter’s own address. Assessed against the merged change and the pinned remediation source.

PR #206 · Patch a716bcb · Merge e460d05

### I-38 | Informational | Acknowledged | `setGenesis` moves the genesis role in one step, with no acceptance

*Source issue #65*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, setGenesis() and withdrawGenesis(), depositFounding(), distributable(), _split()
* `OLYGuild-Whitepaper.md`, lines 307-308

#### Description

`GuildEthRouter.setGenesis` hands the genesis role, and with it everything in `genesisOwed`, to a new address in a single call:

```solidity
/// @notice The genesis wallet hands its role, and what it is owed, to a new address.
function setGenesis(address newGenesis) external {
    if (msg.sender != genesis) revert GuildEthRouter__OnlyGenesis();
    if (newGenesis == address(0)) revert GuildEthRouter__ZeroAddress();
    emit GenesisChanged(genesis, newGenesis);
    genesis = newGenesis;
}
```

The only check is that the new address is not zero, and the new address never has to confirm. From then on only that address can call `withdrawGenesis` or `setGenesis`, and `distributable` leaves `genesisOwed` out, so `distribute` cannot move it either. If the genesis wallet passes an address that cannot call the router, such as a typo nobody holds a key for, a contract that exists only on another chain, or the router itself, its credit is stuck. The router keeps adding to it: 20% of each founding mint in `depositFounding` and 2% of each branch, lot and Seat sale in `_split`.

In our test, 100 founding mints at 0.3 ETH leave genesis owed 6 ETH. The genesis wallet calls `setGenesis(address(router))`, which succeeds. 50 ETH of branch and lot revenue and a 10 ETH Seat sale add 1.2 ETH, so 7.2 ETH is owed, and the router holds exactly that. The old wallet's `withdrawGenesis` and `setGenesis` revert with `OnlyGenesis`, and `distribute` reverts with `NothingToDistribute`. A second run hands the role to `0x…dEaD` and leaves 0.8 ETH owed to an address nobody controls.

#### Impact

Only the genesis wallet's own entitlement is at stake, and only through its own mistake: 7.2 ETH in our test, growing by 2% of later sales. The vault and both Buy & Burn contracts receive the same amounts as after a correct hand-over, and no outside party can trigger the call. The state is also repairable: the owner can upgrade the router to reset `genesis`, and the credit can then be withdrawn in full. It becomes permanent only if the owner has renounced upgrades. The whitepaper describes the hand-over as a single action (`OLYGuild-Whitepaper.md:307-308`), so the gap is the missing confirmation, not a broken promise.

#### Recommendation

Make the hand-over two-step: `setGenesis` stores a `pendingGenesis`, and a new `acceptGenesis`, called by `pendingGenesis`, moves the role. Reject `address(this)` in `setGenesis`, and let the current genesis cancel a pending hand-over.


#### Fix review

The team accepts single-step transfer of the controlled genesis role.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-39 | Informational | Acknowledged | The FarmKeeper migration script lifts the deadline cap and upgrades in separate transactions

*Source issue #66*

#### Affected code

* `script/ethereum/UpgradeFarmKeeperTickRangeMigration.s.sol`, prepare(), run()
* `src/FarmKeeper.sol`, setMaxDeadlineSeconds(), _beforeDeadline()
* `src/libs/FarmKeeperMigrationLib.sol`, farm id check

#### Description

The FarmKeeper tick-range migration has already run on chain, so this is about any reuse of the script. Both of its paths change the keeper's deadline cap and run the upgrade in separate transactions, and nothing ties those transactions together. If the sequence stops halfway, the cap stays lifted.

`prepare` prints three calls for the owner to send, possibly days later:

```solidity
console2.log("OWNER, in order, before the deadline:");
console2.log("  1) FarmKeeper.setMaxDeadlineSeconds(0)");
console2.log("  2) FarmKeeper.upgradeToAndCall(new impl, data):");
console2.logBytes(data);
console2.log("  3) FarmKeeper.setMaxDeadlineSeconds", cap);
```

Step 1 does not raise the cap just enough for the migration. It sets it to 0, which `_beforeDeadline` reads as no cap at all:

```solidity
if (maxDeadlineSeconds != 0) {
    require(deadline <= block.timestamp + maxDeadlineSeconds, FarmKeeper_DeadlineExceedsMax());
}
```

Three things can leave the keeper in the wrong state:

1. **The steps run apart.** Under a `TimelockController` with an open executor, as `DeployOLYGovernor` sets one up, anyone can execute each ready operation on its own. In our test, a stranger executes step 1 alone. The cap goes from 120 seconds to 0, a `depositToFarm` with a deadline 365 days ahead is accepted, and the cap is still 0 five days later. If the stranger runs step 1 and then step 3, step 2 reverts with `FarmKeeper_DeadlineExceedsMax`. Step 1 is then spent, so the owner has to schedule everything again.
2. **The restore value is stale.** Step 3 restores the cap that `prepare` read when it ran. In our test, `prepare` prints 120 seconds and the owner moves the cap to 600 seconds the next day. After the three calls the cap is 120 seconds again, and a deposit with a 300-second deadline reverts.
3. **The farm list changes.** The payload freezes the farm ids, and the keeper reverts on an id that no longer exists. In our test, the owner removes the WETH/SPX farm after `prepare`. Step 2 then reverts with `FarmKeeperMigrationLib_InvalidFarmId` after step 1 has already set the cap to 0, and a 365-day deposit goes through.

`run` has the same shape. It broadcasts three transactions:

```solidity
if (originalCap != 0 && originalCap < MIGRATION_WINDOW) FARM_KEEPER.setMaxDeadlineSeconds(MIGRATION_WINDOW);
UUPSUpgradeable(address(FARM_KEEPER))
    .upgradeToAndCall(
        address(newImpl), abi.encodeCall(IFarmKeeper.migrateFarmTickRanges, (ids, ranges, deadline))
    );
if (FARM_KEEPER.maxDeadlineSeconds() != originalCap) FARM_KEEPER.setMaxDeadlineSeconds(originalCap);
```

Its checks after `vm.stopBroadcast()` read forge's simulation, not the chain. On chain, the upgrade can still revert after the widening has landed. In our test, a trader spends 0.314 WETH to push the WETH/SPX pool just past its 2% band, and the upgrade reverts with `FarmKeeperUniLib_SpotPriceOutOfRange`. Inclusion after the 1-hour deadline reverts it with `FarmKeeper_Expired` instead. Either way, a broadcaster that stops at the failed receipt leaves the cap at 3,600 seconds instead of 120, and a stranger's deposit with a one-hour deadline is accepted.

The control run shows that a cap raised only to `deadline - block.timestamp` (1,036,800 seconds in our test) is enough. The upgrade with the printed payload goes through, and a 365-day deadline is still refused.

#### Impact

None of this has happened. The owner, an EOA, ran `run` directly and the migration landed, so the cap is back at 120 seconds and nothing is at risk today. For any reuse of the script, a stopped or reordered sequence leaves the keeper's deadline cap off, or 30 times looser, for `depositToFarm`, `swapNativeForFarm` and `removeFarm` until the owner notices. While it is lifted, a keeper transaction signed with a far-off deadline stays executable at whatever pool state exists when it lands. No funds are lost in any of our runs, because every call still checks the pool's price band. Each case also needs the trusted owner to send the steps as unlinked operations, change the cap or the farm set in the gap, or stop after a failed receipt. One owner call restores the cap.

#### Recommendation

Send the cap change, the upgrade and the restore as one atomic unit, for example a timelock `scheduleBatch` or a small helper contract the owner calls, so a reverting upgrade also undoes the cap change. Better still, pass a deadline that fits under the live cap, so the cap never moves. If the steps must stay separate, raise the cap only to `deadline - block.timestamp`, never to 0, have the owner read the restore value right before step 1, and read the implementation and the cap back from the chain after the broadcast.


#### Fix review

The team records that the migration already ran on mainnet and treats the script as a historical record.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-40 | Informational | Acknowledged | `prepare` lacks the farm-count check that `run` has, so a farm added in between is skipped

*Source issue #67*

#### Affected code

* `script/ethereum/UpgradeFarmKeeperTickRangeMigration.s.sol`, prepare(), run(), _targets()
* `src/libs/FarmKeeperMigrationLib.sol`, farm id check

#### Description

`prepare` builds the `upgradeToAndCall` payload from the farm list at the moment it runs, and its NatSpec expects the owner to send it days later:

```solidity
(, bytes32[] memory ids, FarmKeeperTickRangeLib.TickRange[] memory ranges) = _targets();

vm.startBroadcast();
impl = address(new FarmKeeper());
vm.stopBroadcast();

data = abi.encodeCall(IFarmKeeper.migrateFarmTickRanges, (ids, ranges, deadline));
```

When the payload executes, the keeper only checks that each listed id still exists (`FarmKeeperMigrationLib`). It never asks whether the list is complete. `run` at least compares the farm count, with `require(FARM_KEEPER.farmViews().length == farms.length, "farm count changed")`. `prepare` prints nothing like it, so a farm enabled between `prepare` and execution is silently left out.

In our test, the owner enables the USDC/WETH 0.3% pool as a farm one day after `prepare`, then sends the three printed calls. All of them succeed. The keeper now holds 10 farms while the payload moved 9. The new farm keeps its enable-time range, -159,960 to 249,960, and `L1FarmTickRanges.rangeOf` reverts with `L1FarmTickRanges_UnknownFarm` for it, so the range table has no entry the owner could have used. Nothing in the procedure reports the gap.

#### Impact

The migration has already run on chain. The owner ran `run` directly, and `prepare` was never used, so no farm was skipped and there is no present harm. This is about the correctness of `prepare` for any reuse. A skipped farm loses nothing: it keeps the range every newly enabled farm gets, and the owner can migrate it with its own calls. It also needs the trusted owner to change the farm set between `prepare` and sending the calls, and then miss that the payload no longer matches.

#### Recommendation

Have `prepare` print a pre-check for the owner to run just before sending, namely that `farmViews()` returns exactly the payload's ids, and a post-check that reads every farm's stored range. A sturdier option is to build `ids` from `farmViews()` at execution time inside a small helper contract, so the payload always matches the live farm set.


#### Fix review

The team records that the migration already ran on mainnet and treats the script as a historical record.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-41 | Informational | Acknowledged | The FarmKeeper migration script has no guard against a second run

*Source issue #68*

#### Affected code

* `script/ethereum/UpgradeFarmKeeperTickRangeMigration.s.sol`, run(), _targets()
* `src/libs/FarmKeeperMigrationLib.sol`, _migrateFarm()

#### Description

`run` has no "already migrated" guard. `_targets` sends every live farm with its table range and never compares it to the range the farm already has:

```solidity
farms = FARM_KEEPER.farmViews();
ids = new bytes32[](farms.length);
ranges = new FarmKeeperTickRangeLib.TickRange[](farms.length);
for (uint256 i; i < farms.length; ++i) {
    ids[i] = farms[i].id;
    ranges[i] = L1FarmTickRanges.rangeOf(farms[i].id);
}
```

The keeper then closes and re-mints each farm even when the new range equals the old one (`_migrateFarm`). The script's post-checks confirm only the ranges, which are the same before and after, so a second run reports success too.

In our test, on the live keeper after the migration, every farm already sits at its table range. A re-run still gives all 9 farms new token ids at identical ticks and leaves 8 empty V3 NFTs in the keeper. The ETH/OLY V4 position comes back 5% smaller, from 9.384e21 to 8.915e21 liquidity, because the V4 re-mint applies the farm's 500 bps `liquiditySlippage`. That leaves 1.56 ETH and 141,349 OLY idle outside the position. The upgrade transaction alone uses about 6.4M gas, and the script prints "All farms migrated to their tick ranges."

#### Impact

The migration has already run once, and nothing has re-run it, so there is no present harm. This is about script correctness: only the trusted owner can send a second run, and only by mistake. Even then no principal is lost. Each farm's value changes by about 1 wei, the gas costs about 0.00076 ETH at the test's base fee, and any account can put the idle ETH/OLY balance back to work with one `depositToFarm`. Until then that 5% earns no fees, and every farm's full liquidity is closed and re-minted in a public transaction that only the price band protects.

#### Recommendation

In `_targets`, skip farms whose stored range already equals `L1FarmTickRanges.rangeOf(id)`, and stop with a clear message when no farm needs a move. Before broadcasting, check whether the live implementation already supports `migrateFarmTickRanges`, and refuse to upgrade again unless the operator confirms it.


#### Fix review

The team records that the migration already ran on mainnet and treats the script as a historical record.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-42 | Informational | Acknowledged | A share the router parked stays parked after its destination recovers until someone calls `flush`

*Source issue #70*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, _push(), flush()
* `OLYGuild-Whitepaper.md`, line 309
* `README.md`, line 148, line 156

#### Description

When a destination refuses its share, `GuildEthRouter._push` parks it in `pending[to]`. A later push to the same destination sends only its own `amount` and never looks at what is parked:

```solidity
/// @dev A refusal parks the amount in `pending` for `flush`.
function _push(address to, uint256 amount) internal {
    if (amount == 0) return;
    uint256 gasBefore = gasleft();
    (bool sent,) = to.call{value: amount}("");
    if (sent) {
        emit Sent(to, amount);
    } else {
        if (gasleft() <= gasBefore / 64) revert GuildEthRouter__InsufficientGas();
        pending[to] += amount;
        totalPending += amount;
        emit SendFailed(to, amount);
    }
}
```

The parked balance moves only through a separate `flush(to)` call. So once the destination accepts ETH again, the backlog waits in the router until someone thinks to call it. The whitepaper says the router needs no keeper and routes ETH on arrival without a manual trigger. (`OLYGuild-Whitepaper.md:309`).

The easiest way to reach it is the farm keeper refusing the vault's 66% while every farm's allocation points are 0, a case the README already lists as owner-gated and owner-reversible (`README.md:148`). Restoring the points makes the keeper accept ETH again, but nothing tells the router.

In our test, the keeper has two WETH farms, both at 0 points, and a 0.05 ETH branch sale parks 0.033 ETH for it. The points go back to 100, and five more branch sales over five days pay 3.1 ETH. The keeper takes exactly its 66% of those sales (plus ETH it had queued earlier), while `pending[keeper]` stays at 0.033 ETH the whole time. It drops to 0 only when the test calls `flush(keeper)` by hand.

#### Impact

A parked share reaches the vault, or a Buy & Burn contract, late, and only after someone calls `flush`. Every refusal window adds to the idle balance in the router. No ETH is lost: `flush` is open to anyone and sends the full amount to the destination it was owed to. The README itself treats parking in `pending` as expected behaviour (`README.md:156`), and the main trigger is a known owner action, so this is a gap between the whitepaper's "nothing has to be triggered by hand" and how the router actually recovers.

#### Recommendation

When a push to `to` succeeds and `pending[to]` is non-zero, clear it and send it in the same call, so the next sale carries the backlog. If manual recovery is the intended design, reword the whitepaper line to say that a refused share waits for anyone's `flush`, and alert on `SendFailed`.


#### Fix review

The team relies on the public flush function to retry a parked payment after the destination recovers.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-43 | Informational | Open | Once the keeper's ETH intake costs more than a block, the vault's share of every Guild sale is stuck in the router

*Source issue #71*

#### Affected code

* `src/robinhood/farm/libs/RHFarmKeeperLib.sol`, distributeEth(), WETH deposit in allocateEthToFarm()
* `src/robinhood/farm/RHFarmKeeper.sol`, receive()
* `src/robinhood/guild/GuildEthRouter.sol`, _push(), flush()
* `DEPLOYMENTS.md`, line 71

#### Description

The router sends the vault's 66% of every Guild sale to `RHFarmKeeper.receive`, which hands it to `distributeEth`. That intake walks every farm, and the keeper has no cap on how many farms it holds:

```solidity
for (uint256 i = 0; i < farmCount; i++) {
    Farm storage farm = farms.at(i);

    uint256 allocation;
    if (i == farmCount - 1) {
        allocation = totalEth - distributed;
    } else {
        allocation = (uint256(farmAllocPoints[farm.id]) * totalEth) / uint256(ep.totalAllocPoints);
    }

    allocateEthToFarm(farm, farm.farmType, allocation, isWethToken);
```

Each WETH-paired farm also makes its own `IWETH9.deposit`, so the cost grows by about 34,000 gas per farm. Once one intake costs more than a block, the keeper can never accept a vault leg. The sale still goes through: the out-of-gas happens inside the keeper's proxy, implementation and library frames, each of which returns the 1/64 it kept, so `_push` passes its gas check and parks the leg in `pending[keeper]`. The only way out is `flush`, which forwards all its gas to the same `receive` and so fails at any gas limit.

In our test, the keeper has 1,000 WETH farms and one intake costs 34,092,165 gas, above the 32,000,000 default block gas limit of an Arbitrum Nitro chain. Three 0.05 ETH branch sales sent with 32,000,000 gas each succeed, the router parks 0.099 ETH (66% of the 0.15 ETH paid), the farms are credited nothing, and `flush(keeper)` with 32,000,000 gas fails. With 9 farms, the same sale with the same gas delivers the vault's share. At the measured cost the limit sits at roughly 940 WETH-paired farms.

#### Impact

Past that farm count, the vault's share of every Guild sale stays in the router and the Guild's liquidity gets nothing from sales. No ETH is lost: once the keeper owner removes enough farms, a `flush` delivers the full parked amount. It needs the trusted keeper owner to add about 940 or more WETH-paired farms, while the deployment runs nine (`DEPLOYMENTS.md:71`), and nobody gains from it. The unbounded loop lives in the keeper. The router is only where the effect shows. Nothing in either contract warns before the limit is crossed.

#### Recommendation

Cap the keeper's farm count well below the point where one intake approaches the block gas limit. Alternatively, keep the ETH intake constant-cost by adding incoming ETH to `pendingEth` and distributing it to farms in a separate, paginated call.


#### Fix review

The auditor closed the issue as not planned. The router changes address failures during ETH routing, and the farm keeper intake still depends on the number of farms.

Issue #71

### I-44 | Informational | Fixed | A destination that reverts with large revert data makes every Guild sale revert instead of parking its share

*Source issue #72*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, _push(), _split()
* `README.md`, line 156

#### Description

`GuildEthRouter._push` promises that a refusal parks the share, and sends it with a plain `call`:

```solidity
/// @dev A refusal parks the amount in `pending` for `flush`.
function _push(address to, uint256 amount) internal {
    if (amount == 0) return;
    uint256 gasBefore = gasleft();
    (bool sent,) = to.call{value: amount}("");
    if (sent) {
        emit Sent(to, amount);
    } else {
        if (gasleft() <= gasBefore / 64) revert GuildEthRouter__InsufficientGas();
        pending[to] += amount;
        totalPending += amount;
        emit SendFailed(to, amount);
    }
}
```

The `(bool sent,)` form ignores the return data, but under the project's settings (solc 0.8.30, optimizer on, no via-IR) the compiler still copies all of it into memory right after the call. That copy is paid from the 1/64 of gas the router kept for itself, and memory costs the router as much as it cost the callee to build the payload. A destination that refuses ETH with a large revert payload therefore drives the router out of gas before it reaches the 1/64 check or the parking code, and the whole transaction reverts. `_split` pushes the vault, V1 and V2 legs on every sale path, so one such destination stops them all.

In our test, Buy & Burn V2 reverts with as much data as its gas can pay for, 3,670,016 bytes when given 29M gas. Branch purchases sent with 1M, 5M and 30M gas all revert, and a direct 1 ETH payment to the router with 30M gas reverts with empty revert data: the router ran out of memory gas rather than hitting its own `GuildEthRouter__InsufficientGas`. Nothing is sold and nothing is parked. In the control run, a V2 that refuses with a short reason has its 0.008 ETH share parked as intended.

#### Impact

While a destination refuses this way, every Guild sale reverts: branch purchases, discount-window lots, Seat sales and founding mints. No ETH is lost, since buyers keep their ETH when the sale reverts. The destinations are the vault and the two Buy & Burn contracts, chosen by the owners, and the README states that "Every destination is our own contract (vault, Buy & Burn) and none of them burns gas on receive" (`README.md:156`). A destination that blocks the router by gas is already acknowledged. This is a second path to the same effect that needs the team's own contract to revert with a huge payload, which an honest one does not do. It does make the code comment "A refusal parks the amount" wrong for large revert data.

#### Recommendation

Send the share with a call that copies no return data, for example `assembly { sent := call(gas(), to, amount, 0, 0, 0, 0) }`, so any refusal reaches the parking branch whatever the callee returns.


#### Fix review

The router skips copying return data during ETH payouts so large return data does not prevent handling a refused transfer. Assessed against the merged change and the pinned remediation source.

PR #203 · Patch bdb3d90 · Merge 253ed61

### I-45 | Informational | Acknowledged | The owner can move the founding sale, and epoch one with it, without limit before the whitelist opens

*Source issue #73*

#### Affected code

* `src/robinhood/guild/GuildMint.sol`, setSchedule(), airdrop()
* `src/robinhood/guild/OLYGuild.sol`, startIssuance()
* `OLYGuild-Known-Issues.md`, lines 47-48
* `OLYGuild-Whitepaper.md`, lines 94-96

#### Description

The known-issues page says anyone can start epoch one at sell-out or 7 days after the whitelist opens if the 300M budget is on hand, and says the owner cannot move that date. (`OLYGuild-Known-Issues.md:47-48`). Before the whitelist opens, the owner can move it as often and as far as they like.

`GuildMint.setSchedule` locks only once the current whitelist start has passed, and asks of the new dates only that they lie in the future:

```solidity
function setSchedule(uint64 _whitelistStart, uint64 _publicStart, bytes32 _merkleRoot) external onlyOwner {
    if (whitelistStart != 0 && block.timestamp >= whitelistStart) revert GuildMint__AlreadyOpen();
    if (
        _whitelistStart < block.timestamp || _publicStart <= _whitelistStart
            || _publicStart >= _whitelistStart + guild.FOUNDING_PERIOD()
    ) revert GuildMint__InvalidConfig();
```

`airdrop` has no schedule check, so founding Seats can exist before the sale is set, and `OLYGuild.startIssuance` measures the founding period from the live value:

```solidity
if (minted < FOUNDING_NFTS) {
    // An NFT exists, so the sale is wired; it opens at its whitelist start
    uint256 opened = IGuildMintSchedule(guildMint).whitelistStart();
    if (opened == 0 || block.timestamp < opened + FOUNDING_PERIOD) revert OLYGuild__FoundingOpen();
}
```

Every reschedule moves epoch one with it, and nothing ever locks the schedule while the sale has not opened.

In our test, the owner airdrops 50 Seats, schedules the whitelist, and moves it 30 days out six times, each time one second before it would open. 180 days after the airdrop, `startIssuance` still reverts with `OLYGuild__FoundingOpen`, the whitelist is due in one more day, and the 50 Seats have received no issuance. In the control run, once the whitelist has opened, `startIssuance` succeeds 7 days later.

#### Impact

Holders of airdropped Seats get no issuance for as long as the owner keeps moving the sale, and their Seats are soulbound, so they cannot sell while they wait. This needs the trusted owner, and no ETH is at stake because nothing has been sold. The whitepaper ties the guarantee to the opening ("seven days after it opens ... the owner can neither start it earlier nor hold it back", `OLYGuild-Whitepaper.md:94-96`), the `setSchedule` comment says rescheduling is allowed until then, and an owner who never calls `setSchedule` after an airdrop delays the Seats just the same. What remains is that a published on-chain schedule is not binding, and the known-issues line reads as if the owner had no say over epoch one at all.

#### Recommendation

Once a schedule is set, let `setSchedule` only bring the dates forward, or bound how far the whitelist start can move from the first schedule. If free rescheduling before the opening is intended, say so in `OLYGuild-Known-Issues.md:47-48`.


#### Fix review

The team confirms the owner can move the sale until it opens and updates the known-issues documentation.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-46 | Informational | Fixed | `GuildPayouts` lets unsynced revenue repay an earlier loss, against its own comment

*Source issue #74*

#### Affected code

* `src/robinhood/guild/GuildPayouts.sol`, sync(), _claimToken(), _bookRate(), _pendingRate()
* `src/robinhood/guild/GuildRewardSplitter.sol`, distribute()
* `audits/ACKNOWLEDGED.md`, lines 330-336

#### Description

`GuildPayouts.sync` states the rule it is meant to keep:

```solidity
uint256 bal = _balanceOf(t);
// Book any shortfall first, so new revenue never repays an earlier loss.
uint256 r = _bookRate(t, bal);
uint256 owed = Math.mulDiv(accounted[t], r, WAD, Math.Rounding.Ceil);
```

Both `sync` and `_claimToken` check for a shortfall against the whole token balance:

```solidity
uint256 held = _balanceOf(t);
uint256 amt = Math.min(Math.mulDiv(units, _bookRate(t, held), WAD), held);
```

`_pendingRate` books a loss only when `accounted * rate` exceeds that balance. The ledger keeps no record of its last synced balance, so it cannot tell an earlier loss from a later deposit. If tokens arrive without a sync after a loss nobody has booked yet, they fill the gap: no haircut is booked, the older units are paid at the full rate out of the new tokens, and the running cycles never see them.

In our test, 1,000 tokens are synced, 250 into each schedule's cycle 0. After cycle 0 ends, the issuer burns 400 of the ledger's tokens, leaving 600, and then 400 new tokens are sent straight to the ledger. Alice, owed 250 from cycle 0, claims and receives the full 250 with the rate still at 100%. The next `sync` books nothing to the running cycle 1, and Bob's claim from it pays 0. In the control run, the same 400 arrive after a sync: the rate drops to 60%, Alice receives 150 and Bob 100 (less 1 wei of rounding).

#### Impact

The running cycles lose new revenue to older entitlements: in our test Bob's cycle loses 100 tokens and Alice gains 100, and the other three schedules' running cycles lose their quarter of the 400 the same way. The amount moved is the smaller of the unbooked loss and the unsynced arrival. It takes two unusual events in order: an issuer seizure or burn of a payout token held by the ledger, and then tokens reaching the ledger without a sync before anyone books the loss. Every protocol revenue path syncs first, since `GuildRewardSplitter.distribute` syncs before and after each delivery, so the misrouted tokens are a third party's direct transfer. No booked unit is cut, nothing is frozen, and no one profits by causing it. The same class is acknowledged for `StockPayouts` with "direct-transfer cases remaining" (`audits/ACKNOWLEDGED.md:330-336`). `GuildPayouts` repeats it while its comment promises the opposite.

#### Recommendation

Store the balance each `sync` leaves per token and, in `sync` and `_claimToken`, book a shortfall against the smaller of that synced balance and the current balance, so anything above the synced balance is treated as new revenue. If the current behaviour is accepted, correct the comment at `GuildPayouts.sol:155`.


#### Fix review

The comment now explains that direct token transfers can cover a shortfall before it is booked. This addresses the discrepancy through the documentation option in the finding. Assessed against the merged change and the pinned remediation source.

PR #204 · Patch 6950136 · Merge dc5cb4a

### I-47 | Informational | Acknowledged | Payout ledger cannot carry open entitlements through a payout-token reissue, migration or conversion

*Source issue #75*

#### Affected code

* `src/robinhood/guild/GuildPayouts.sol`, NatSpec, sync(), _claimToken(), _bookRate(), _pendingRate()
* `src/robinhood/guild/GuildUpgradeable.sol`, GuildUpgradeable

#### Description

`GuildPayouts` keeps a separate ledger for each token address and promises that amounts owed remain claimable indefinitely after the cycle ends, with no deadline or clawback (NatSpec). That promise does not hold through a corporate action on a payout token: a burn-and-reissue at a new address, a migration that holders must run themselves, or a conversion into another asset.

Once the old token's balance drops to zero, the next `sync` or claim books its rate down to the floor of 1 in `_pendingRate`:

```solidity
r = rate(t);
uint256 u = accounted[t];
if (Math.mulDiv(u, r, WAD) <= held || r == 1) return r;
r = Math.max(Math.mulDiv(held, WAD, u), 1);
```

Whatever replaces it, the successor token or the cash an issuer pays out, lands at a different address with an empty ledger, so `sync` books it as fresh revenue, 25% into the running cycle of each schedule:

```solidity
uint256 quarter = Math.mulDiv(bal - owed, WAD, r) / SCHEDULES;
if (quarter == 0) continue;
uint256 units = quarter * SCHEDULES;
accounted[t] += units;

for (uint256 s; s < SCHEDULES; ++s) {
    pot[s][currentCycle(s)][t] += quarter;
}
```

Nothing maps the old token's open units onto what replaces it. The ledger also cannot act as a holder when an issuer asks holders to swap their tokens: its only token-moving code is the claim transfer in `_claimToken`, and `GuildUpgradeable` adds only the upgrade and renounce switches. Neither anyone nor the owner can make it call an issuer's `migrate` or `redeem`.

In our test, a stand-in issuer token A is synced with 1,000 tokens, 250 per schedule, and Alice is owed 250 A from an ended 28-day cycle. The issuer burns all 1,000 A from the ledger and mints 1,000 B to it. After one `sync`, A's rate is 1, the ended cycle holds no B and the running cycle holds 250 B. Alice claims 0 A and 0 B, and Bob, the running cohort, claims 250 B. In a holder-run migration, a wallet swaps 10 old tokens without trouble while a `migrate` call on the ledger fails from anyone, the owner included. Once the issuer burns the unmigrated balance, Alice receives 0 and the ledger holds no new tokens. In a conversion at 2 USDG per token, Alice receives 0 and Bob receives the 500 USDG that was owed to her.

#### Impact

If a payout token goes through such an action, members with unclaimed payouts in it lose them, and the cohorts of the running cycles receive their value. The ledger's total holdings do not change. The value moves from one group of members to another. The issuer action is assumed, not shown: our tests use a stand-in token, and we found nothing showing that USDG or the Robinhood stock tokens ever burn and reissue at a new address or require holders to migrate. Given such an event, the ledger applies its documented shortfall and new-revenue rules exactly, so the only break is with the "claimable forever" promise. The owner can also repair it with an upgrade that maps the open units, as long as it lands before the running cycles end or before the issuer's migration deadline.

#### Recommendation

Add an owner-gated migration that maps a token's open units, pot by pot, onto its successor at the issuer's ratio, and that can call a whitelisted issuer contract to migrate, convert or redeem a held token, crediting what comes back to the old token's pots. Have `sync` refuse a token flagged as a pending successor until that migration has run.


#### Fix review

The team would use an upgrade to preserve open payout units if an issuer announces a token migration or reissue.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-48 | Informational | Acknowledged | Freezing OLYGuild before GuildPayouts leaves no way around a broken payouts hook

*Source issue #76*

#### Affected code

* `src/robinhood/guild/GuildUpgradeable.sol`, renounceUpgrades(), _authorizeUpgrade()
* `src/robinhood/guild/OLYGuild.sol`, setPayouts(), _notifyPayouts()
* `script/robinhood/DeployGuild.s.sol`, lines 269-270
* `audits/ACKNOWLEDGED.md`, line 54

#### Description

`renounceUpgrades` freezes each Guild proxy on its own, with no check on which contract goes first:

```solidity
function renounceUpgrades() external onlyOwner {
    upgradesRenounced = true;
    emit UpgradesRenounced();
}
```

The order matters for OLYGuild and GuildPayouts. OLYGuild calls the payouts hook on every mint, branch purchase and exit through `_notifyPayouts`, and the hook address can be set only once, before the first NFT (`setPayouts`):

```solidity
function _notifyPayouts(uint256 nftId, uint256 branches) internal {
    IGuildPayoutsHook(payouts).onBranchesChanged(nftId, branches);
}
```

While OLYGuild is still upgradeable, a GuildPayouts whose hook reverts can always be routed around: the owner upgrades OLYGuild to point the hook at a working contract. Once OLYGuild is frozen, that repair is gone. The safe order exists only as a printed line in the deploy script: "then GuildPayouts no later than OLYGuild" (`DeployGuild.s.sol:269-270`).

In our test, the owner freezes OLYGuild while GuildPayouts is still upgradeable, installs a GuildPayouts release whose `onBranchesChanged` reverts, and then freezes that release. `retireBranch` and `buyBranch` both revert with "hook broken", the repair upgrade of OLYGuild reverts with `GuildUpgradeable__UpgradesRenounced`, and all 300,000,000 OLY stay in OLYGuild. In the control run, with GuildPayouts frozen first, the owner upgrades OLYGuild to repoint the hook and the member exits with 2,473,454 OLY.

#### Impact

If it happens, every exit, branch purchase and Seat sale stops for good, and the member ledgers and the unissued budget, 300,000,000 OLY in our test, stay locked in OLYGuild. Getting there takes three deliberate owner acts: freezing OLYGuild first, shipping a GuildPayouts release whose hook reverts, and freezing that release as well. The middle step is an owner mistake rather than a defect in this code. The deploy script tells the operator not to call `renounceUpgrades` at all and gives the safe order if they do, and the team has acknowledged that the switch is per contract and unused (`ACKNOWLEDGED.md:54`). An owner who follows the script never reaches this state. The gap is that the code does not enforce the order the script requires.

#### Recommendation

Override `renounceUpgrades` in OLYGuild so it reverts unless `GuildPayouts(payouts).upgradesRenounced()` is already true. Alternatively, call the hook with `try/catch` so a failing payouts contract cannot block exits.


#### Fix review

The review notes point to the existing internal acknowledgment of the upgrade freeze ordering.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-49 | Informational | Acknowledged | `OLYAuction` cannot give up upgrades, so its owner can undo the one-way `retire`

*Source issue #77*

#### Affected code

* `src/OLYAuction.sol`, retired, _authorizeUpgrade(), renounceOwnership(), retire()
* `src/robinhood/guild/GuildUpgradeable.sol`, renounceUpgrades()
* `audits/ACKNOWLEDGED.md`, line 59
* `DEPLOYMENTS.md`, lines 175-176

#### Description

OLYAuction describes retirement as final. The `retired` flag is marked "One-way", `retire` says it retires the auction "for good" and stops "all future rounds", and the deployment plan calls it "one-way" and says it "blocks every later round" (`DEPLOYMENTS.md:175-176`). The code has no way to make that true. `_authorizeUpgrade` checks only the owner:

```solidity
/// @notice Authorizes contract upgrades. Restricted to the owner.
function _authorizeUpgrade(address newImplementation) internal override onlyOwner {}
```

The Guild proxies inherit `renounceUpgrades` from `GuildUpgradeable`, a one-way switch that `_authorizeUpgrade` checks. OLYAuction inherits `UUPSUpgradeable` directly and has no such switch, and `renounceOwnership` is disabled. No state of the contract takes the upgrade power away, so the owner can install new code after `retire` that clears `retired` and moves whatever OLY the pool still holds.

In our test, a round reserves 60,000,000 OLY for a buyer, the Guild's 400,000,000 is bridged, and `retire` sets `retired` with the buyer's 60,000,000 still in the pool. A call to `renounceUpgrades()` fails because the function does not exist. One `upgradeToAndCall` then clears `retired`, zeroes `totalReservedTokens` and sends the 60,000,000 OLY to the owner's wallet, and the buyer's `claim(1)` reverts.

#### Impact

Retirement is only as final as the owner key. After `retire`, the owner can clear the flag, start new rounds, and take OLY the pool still holds for buyers of past rounds. This needs the trusted owner to act maliciously or the key to be stolen, and the team has acknowledged that owner actions run without a timelock (`ACKNOWLEDGED.md:59`). Under the deployment plan no round runs before `retire`, so the pool is empty afterwards and there are no buyer reserves to take. What fails is the documented guarantee: nothing in the contract can make `retire` permanent.

#### Recommendation

Add a one-way `renounceUpgrades` to OLYAuction, as in `GuildUpgradeable`, check it in `_authorizeUpgrade`, and set it inside `retire`. If upgrades must stay possible, reword the NatSpec and `DEPLOYMENTS.md` to say that retirement is final only for the current implementation.


#### Fix review

The team retains upgrade authority and documents retirement as one-way for the reviewed implementation.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-50 | Informational | Acknowledged | Auction claims raise staking inflation for days the OLY still sat in the auction

*Source issue #78*

#### Affected code

* `src/OLYAuction.sol`, claim()
* `src/libs/StakingRewardsLib.sol`, distributeDailyInflation(), inflationBaseSupply()
* `src/StakingVault.sol`, syncInflation()
* `DEPLOYMENTS.md`, lines 168-176

#### Description

The StakingVault issues inflation on a base that leaves out the OLY held by OLYAuction (`inflationBaseSupply`), and it prices every day since the last sync in one step, on the base as it stands at that moment (`distributeDailyInflation`):

```solidity
// Use circulating supply instead of totalStaked for dynamic APY (HEX-style)
uint256 totalInflationForPeriod = StakingCalculations.calculatePeriodInflation(
    inflationBaseSupply(p.oly), ANNUAL_INFLATION_RATE_BPS, p.launchTime, startTimestamp, endTimestamp
);
```

`OLYAuction.claim` moves OLY out of the auction without syncing the vault first:

```solidity
uint256 balanceBefore = IERC20(address(oly)).balanceOf(msg.sender);
IERC20(address(oly)).safeTransfer(msg.sender, claimableAmount);
uint256 receivedAmount = IERC20(address(oly)).balanceOf(msg.sender) - balanceBefore;
```

The next sync therefore prices every gap day as if the claimed OLY had been circulating, even though it sat in the auction, outside the base, on each of those days. Anyone can call `syncInflation`, so a buyer can claim and sync in the same transaction and pick the moment.

In our test, a round of 60,000,000 OLY has one buyer and inflation was last synced 10 days earlier. Synced before the claim, those 10 days are priced on a base of 100,000,000 OLY and issue 136,986 OLY. Claimed first, the base is 160,000,000 OLY and the same 10 days issue 219,178 OLY. That is 82,191 OLY of extra inflation, 8,219 OLY per gap day, which equals 60,000,000 × 5% / 365.

#### Impact

Each claim adds `claimed × 5% / 365` OLY of inflation for every day since the last sync. The extra goes to the stakers present at the sync and comes out of the capped inflation pool that later stakers would draw on. The pricing rule itself lives in `StakingRewardsLib`, and any change to an excluded holder's balance has the same effect. `claim` is the trigger in this contract. It needs an auction round, which only the owner can start, and not before 2027-10-15 on the live deployment. The deployment plan retires the auction without running any round, so this matters only if the owner runs a round before `retire`, or never retires the pool.

#### Recommendation

Call the StakingVault's `syncInflation()` at the start of `OLYAuction.claim`, before the transfer, so completed days are priced on the pre-claim base.


#### Fix review

The team’s operating plan funds the Guild and retires the Ethereum auction without starting another round.

PR #220 · Patch e17e887 · Merge 9bc275f

### I-51 | Informational | Acknowledged | An emptied Guild can only be restarted by the owner activating the Seat auction

*Source issue #79*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, mintNft()
* `src/robinhood/guild/GuildSeatAuction.sol`, activate(), buyNft()
* `OLYGuild-Whitepaper.md`, lines 101-104
* `audits/ACKNOWLEDGED.md`, line 411
* `DEPLOYMENTS.md`, line 204

#### Description

After epoch one, the only way into the Guild is the Seat auction, and that auction stays dormant until the owner turns it on. `mintNft` closes the founding path at epoch one and accepts every other mint only from `GuildSeatAuction`:

```solidity
if (msg.sender == guildMint) {
    if (epochOne != 0) revert OLYGuild__FoundingClosed();
    if (lastNftId >= FOUNDING_NFTS) revert OLYGuild__FoundingSoldOut();
} else if (msg.sender == guildSeatAuction) {
    if (epochOne == 0) revert OLYGuild__FoundingOpen();
```

`buyNft` reverts until `activate` has run, and only the owner can call it:

```solidity
function activate(uint256 openingPrice) external onlyOwner {
    if (activatedAt != 0) revert GuildSeatAuction__AlreadyActive();
    if (!guild.issuanceStarted()) revert GuildSeatAuction__IssuanceNotStarted();
    if (openingPrice < floorPrice || openingPrice < START_MULTIPLIER) revert GuildSeatAuction__InvalidParam();
    activatedAt = block.timestamp;
```

The deployment plan lists that call as optional, "only if new Guild Seats are needed later" (`DEPLOYMENTS.md:204`), while the whitepaper says that when a new Guild Seat is created, "issuance resumes from the same point in the schedule" (`OLYGuild-Whitepaper.md:101-104`). If every Seat leaves after epoch one and the auction was never activated, restarting the Guild rests on the owner alone.

In our test, a single founding Seat retires 10 days after epoch one. For the next 90 days, `GuildMint.mintPublic`, a `mintNft` call through `GuildMint`, `GuildSeatAuction.buyNft` and a non-owner `activate` all revert, and the issuance clock stays at 10 days. Once the owner calls `activate`, a newcomer buys Seat 1,001 and issuance resumes where it stopped.

#### Impact

This is a design note. While the Guild is empty and the owner stays absent, nobody can join, and the unissued budget waits in the contract. No user funds are locked, because an empty Guild has no members holding value in it, and one owner call to `activate` reopens it with the issuance clock intact. Reaching this state takes every founding Seat, up to 1,000, retiring after epoch one, and the team already considers an empty Guild unlikely while it holds 1,000 founding Seats (`ACKNOWLEDGED.md:411`). Neither document promises that anyone other than the owner can create the next Seat.

#### Recommendation

Activate the Seat auction as part of the deployment sequence right after epoch one, or let anyone activate it once the Guild is empty after epoch one, at a rule-based opening price such as a multiple of `floorPrice`.


#### Fix review

The team accepts owner activation of the Seat auction after all Seats exit and documents that the issuance clock waits.

PR #220 · Patch e17e887 · Merge 9bc275f
