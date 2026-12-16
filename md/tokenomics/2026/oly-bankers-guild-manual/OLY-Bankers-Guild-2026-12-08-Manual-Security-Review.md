# Bankers Guild

> OLY allocation, Seat auctions, and payouts on Robinhood Chain

**Audita · Final security audit · December 8, 2026**

## Review details

- **Audit period:** November 20, 2026 to November 27, 2026
- **Remediation period:** November 29, 2026 to November 30, 2026
- **Audited commit:** `5a3076cd64fc140cafcc928c16093bd62652daf7`
- **Remediation commit:** `e460d05a43d5d76b50fb2a4edad293dd729ff23a`
- **Findings:** 4 medium · 7 low · 14 informational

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

Users pay ETH for Guild Seats, branches, and discounted OLY on Robinhood Chain. Members retire branches to withdraw the OLY credited to their Seats after a resolution fee.

The Ethereum auction funds the Guild with 300 million OLY for issuance and 100 million OLY for discount sales. The Guild allocates issuance to active branches and credits discount purchases to Seats. The ETH router distributes sale proceeds, and the reward splitter shares vault harvests between members and stakers.

### Posture: before

#### Auction clocks and availability | M-01 · M-02 · I-02 · M-04 · L-05 · L-06 · I-07 · I-08 · I-09

Price views and auction clocks can diverge from buying availability during halts, pauses, and sell-outs.

#### Founding sale and Seat integration | L-03 · I-03 · L-07 · I-10 · I-12

Schedule and whitelist settings can block minting. Wallet control and metadata affect how holders and integrators use Seats.

#### Payouts and exit accounting | L-01 · I-01 · L-04 · M-03 · I-05 · I-11

Failed splits, rollover timing, and rounding can change payout amounts or timing. Views and documentation can misstate what members accrue.

#### Bridge, retirement and events | L-02 · I-04 · I-06 · I-13 · I-14

Bridge fees affect ticket redemption. Retirement scheduling and event handling affect how operators track balances and future rounds.

### Posture: after

**19 of 25 findings fixed and verified.** The remediation adds independent reward delivery, more precise retirement fees, and ordered payout rollover. It also corrects auction and mint views, strengthens the bridge bid and founding schedule, and improves the events and documentation used by operators.

The team acknowledged six findings covering price decay during sequencer downtime, the timing of pooled fee release, and control of the wallet that holds a soulbound Seat. The documentation now describes these behaviors so operators and members can account for them.

## Findings

### M-01 | Medium | Fixed | Unsold branch sessions restart at twice the last sale and never reach the floor

*Source issue #1*

#### Affected code

* `src/robinhood/guild/BranchAuction.sol`, _rollSession(), _priceAt(), buyBranch()

#### Description

`_rollSession` opens every new session at twice `lastSalePrice`, even when the sessions in between sold nothing. `_priceAt` then measures the decay from the start of the new session, so the curve restarts every 12 hours instead of continuing:

```solidity
function _rollSession() internal returns (uint256 id, uint256 start, uint256 supply) {
    (id, start, supply) = currentSession();
    if (id != currentSessionId) {
        sessionStartPrice = lastSalePrice * START_MULTIPLIER;
        currentSessionId = id;
        soldInSession = 0;
    }
}
```

A 12-hour session covers six 2-hour half-lives, so it shrinks the gap to the floor by a factor of 64. Without a sale, the price can never drop below `floor + (2 × lastSalePrice − floor) / 64`.

Take a last sale of 1.6 ETH just before demand drops. Every following session opens at 3.2 ETH and, if it sells nothing, closes at about 0.099 ETH. If members will pay at most 0.08 ETH, no session sells again, although the documented floor is 0.05 ETH.

This contradicts the docs and the code's own comment:
- **Whitepaper:** the gap "halves every 2 hours, then the price settles at the floor" (`OLYGuild-Whitepaper.md:164`), and "the floor only stops it falling further" (`:194`).
- **Inline comment:** line 181 calls the last sale "the previous session's close", which is false after an unsold session.

The sibling auctions carry the curve through unsold periods:
- `GuildSeatAuction.currentPrice` keeps decaying through unsold days.
- `DiscountWindow.openWindow` opens after an unsold window at that window's closing price.

The team removed this ratchet from both siblings (see `test_adv_seatRatchet_keepsFallingThroughUnsoldDays`), but not from the branch auction.

#### Impact

Branch sales stall until someone pays the stuck minimum. While the stall lasts:
- Seats cannot add branches. Buying branches is the only way a Seat grows past one branch and reaches the 2, 4, 6 and 10-branch payout tiers.
- The vault and Buy & Burn receive no branch revenue.

A core function stops for every member until someone pays more than the market will, and only a purchase at the stuck minimum or an upgrade lowers that price.

#### Recommendation

When a session rolls and the previous one sold nothing, carry the decay forward instead of restarting it. Either:
- open the new session at the previous session's closing price, computed with `GuildMath.halvingDecay` as `DiscountWindow.openWindow` does, or
- measure the elapsed time from the start of the first unsold session after the last sale.

Apply the same rule in `_priceAt` for a session that has not rolled yet, and correct the comment at line 181.

#### Team

The branch curve carries forward across sessions with no sales and keeps declining toward the floor. A sale resets the following session’s opening based on that sale price.

PR #168 · Patch 79c87fb · Merge 69d5fdf

### M-02 | Medium | Acknowledged | Branch auction price keeps falling while the sequencer is down

*Source issue #2*

#### Affected code

* `src/robinhood/guild/BranchAuction.sol`, _priceAt(), _rollSession(), buyBranch()
* `src/robinhood/guild/libs/GuildMath.sol`, halvingDecay()

#### Description

`BranchAuction._priceAt` prices a branch from `block.timestamp - sessionStart` alone, with no check that the chain was producing blocks:

```solidity
function _priceAt(uint256 sessionId, uint256 sessionStart) internal view returns (uint256) {
    // A session not yet rolled opens at 2x the last sale, which is the previous session's close.
    uint256 start = sessionId == currentSessionId ? sessionStartPrice : lastSalePrice * START_MULTIPLIER;
    return GuildMath.halvingDecay(start, floorPrice, block.timestamp - sessionStart, HALF_LIFE);
}
```

Robinhood Chain is an Arbitrum Orbit rollup with a single sequencer. When it stops, nobody can buy, but the gap to the floor keeps halving every 2 hours. A user can bypass the sequencer only through the delayed inbox after 4 days (the chain's [`SequencerInbox`](https://etherscan.io/address/0xBd0D173EEb87D57A09521c24388a12789F33ba96#readProxyContract) has `delaySeconds = 345600`), far longer than the half-life. The first transactions ordered after the restart buy at a price nobody could bid against.

The cheap sale then becomes `lastSalePrice`, and `_rollSession` opens the next session at twice it.

Example, with the deploy script's 0.05 ETH floor and a session opening at 0.4 ETH:
- **Hour 2:** the price is 0.225 ETH, 20 members are ready to buy, and the sequencer stops.
- **Hour 6:** the sequencer restarts at 0.09375 ETH, and the same 20 members buy at that price.

#### Impact

The router, and the vault, Buy & Burn and genesis legs behind it, receive 1.875 ETH instead of 4.5 ETH for the 20 branches, 2.625 ETH less. The next session opens at 0.1875 ETH instead of 0.45 ETH. Sessions run back to back, so almost any multi-hour halt lands in a live session. Arbitrum One, on the same stack, has stopped for about 45 minutes (2021), 7 hours (2022), over 1 hour (2023) and 3 to 4 hours (2023).

#### Recommendation

Count only the time the chain was up: move the session start forward by the recorded downtime before computing the decay, using a sequencer-uptime feed if one exists for Robinhood Chain, or a bounded guardian setter otherwise. Accept buys only after a short grace period once the chain restarts.

#### Team

The team accepted wall-clock decay during sequencer downtime and documented it as a trade-off. The deployed design has no uptime feed or downtime credit.

PR #177 · Patch 17b6fb9 · Merge 51fc147

### M-03 | Medium | Fixed | `rollover` sends an empty cycle's pot to whichever cycle is current when someone calls it

*Source issue #9*

#### Affected code

* `src/robinhood/guild/GuildPayouts.sol`, rollover(), currentCycle(), sync(), claim()

#### Description

`GuildPayouts.rollover` moves the pot of an ended cycle `c` that no Seat qualified for into `currentCycle(s)` at the time of the call, not into cycle `c + 1`:

```solidity
uint256 cur = currentCycle(s);
for (uint256 i; i < tokens.length; ++i) {
    address t = tokens[i];
    uint256 amt = pot[s][c][t];
    if (amt == 0) continue;
    pot[s][c][t] = 0;
    pot[s][cur][t] += amt;
    emit RolledOver(s, c, cur, t, Math.mulDiv(amt, rate(t), WAD));
}
```

`cur` equals `c + 1` only if someone calls `rollover` during cycle `c + 1`. Nothing calls it automatically: `sync` and `claim` never do, and there is no deadline. The first caller after cycle `c + 1` ends picks the receiving cohort by picking the time of the call.

The whitepaper says the pool "moves into the schedule's running cycle rather than being lost" (`OLYGuild-Whitepaper.md:231-232`). When cycle `c` ends, the running cycle is `c + 1`.

Example, on the 90-day schedule (4-branch tier):
1. Cycle 3's pot holds 8 ETH, and no Seat holds 4 branches when it ends.
2. Seats X and Y hold 4 branches at the end of cycle 4, but nobody calls `rollover` during cycle 4.
3. In cycle 5, X and Y drop to 3 branches and Z holds 4. Z calls `rollover(1, 3, [ETH])`, the 8 ETH lands in cycle 5, and Z claims all of it.

Had `rollover` been called during cycle 4, X and Y would each have claimed 4 ETH.

#### Impact

The Seats that qualified for the cycle after an empty one lose the whole moved pot, and the caller chooses which later cohort receives it. In the example X and Y lose 4 ETH each and Z gains 8 ETH. The amount is a full cycle's pot for the schedule, so on the 369-day and 888-day schedules it is a year or more of members' revenue. Empty cycles are most likely early on and for the 6- and 10-branch tiers, and a Seat that gains from a later destination has a reason to wait.

#### Recommendation

Book the pot into cycle `c + 1` instead of `currentCycle(s)`, and carry it on to `c + 2` and beyond while each next cycle has also ended with no weight. Better, move an ended empty cycle's pot inside `sync` and before any claim reads the next cycle's pot, so no manual call is needed.

#### Team

Empty cycles roll their pots forward in order before claims, so the destination follows cycle eligibility and timing rather than the rollover caller. The auditor noted that each hop emits its own event.

PR #174 · Patch 5a4786e · Merge a453eb3

### M-04 | Medium | Acknowledged | Seat auction price keeps falling while the sequencer is down

*Source issue #10*

#### Affected code

* `src/robinhood/guild/GuildSeatAuction.sol`, currentPrice(), buyNft()
* `src/robinhood/guild/libs/GuildMath.sol`, halvingDecay()

#### Description

`GuildSeatAuction.currentPrice` decays the Seat price on wall-clock time from the day after the last sale, or from activation for the first day:

```solidity
uint256 start = (lastSoldDay + 1) * 1 days;
if (start < activatedAt) start = activatedAt;
uint256 elapsed = block.timestamp > start ? block.timestamp - start : 0;
return GuildMath.halvingDecay(lastSalePrice * START_MULTIPLIER, floorPrice, elapsed, HALF_LIFE);
```

During a sequencer halt nobody can buy the day's Seat, but the gap to the floor keeps halving every 4 hours. The 4-day force-inclusion delay is far longer than the half-life, so the first transaction ordered after the restart takes the day's only Seat at the decayed price. `buyNft` then records it as `lastSalePrice`, and the next day opens at twice it.

Example, with the deploy script's 0.2 ETH floor and a day opening at 1.0 ETH:
- **Hour 4:** the price is 0.6 ETH, a buyer is ready, and the sequencer stops.
- **Hour 8:** the sequencer restarts at 0.4 ETH, and the first ordered transaction buys the Seat.

This is a separate issue from #2, which covers `BranchAuction` only. `GuildSeatAuction` has its own price clock, so fixing `BranchAuction` leaves this one open. It needs its own fix.

#### Impact

The router receives 0.4 ETH instead of 0.6 ETH, a third of the sale less. The next day opens at 0.8 ETH instead of 1.2 ETH, which lowers the curve for the days after. The sale runs every day, so almost any multi-hour halt lands on an unsold Seat.

#### Recommendation

Exclude downtime from `elapsed`: move the curve's `start` forward by the recorded downtime, read from an uptime feed or set by a bounded guardian, and accept buys only after a short grace period once the chain restarts.

#### Team

The team documented that Seat prices continue decaying during sequencer downtime. The auction still uses elapsed wall-clock time.

PR #177 · Patch 17b6fb9 · Merge 51fc147

### L-01 | Low | Fixed | One refused ledger transfer blocks both halves of a reward split

*Source issue #3*

#### Affected code

* `src/robinhood/guild/GuildRewardSplitter.sol`, distribute(), _trySync(), initialize()

#### Description

`GuildRewardSplitter.distribute` splits each harvested token 50/50 between members (`GuildPayouts`) and Ethereum stakers (`StockPayouts`).

The splitter has no `pending` fallback for a refused transfer. For an ERC-20 leg, the token's issuer decides whether a transfer goes through, not the ledger.

```solidity
if (!_trySync(stakerPayouts, one) || !_trySync(guildPayouts, one)) continue;
uint256 toMembers = (bal * MEMBERS_BPS) / BPS;
uint256 toStakers = bal - toMembers;
if (t == NATIVE) {
    Address.sendValue(guildPayouts, toMembers);
    Address.sendValue(stakerPayouts, toStakers);
} else {
    IERC20(t).safeTransfer(guildPayouts, toMembers);
    IERC20(t).safeTransfer(stakerPayouts, toStakers);
}
```

Both live reward-token families can refuse a transfer:
- USDG's issuer can freeze an address, and can wipe a frozen one.
- Robinhood stock tokens check a blocklist on the sender, the recipient and the caller, and can be paused.

If the token refuses the transfer to `StockPayouts`, the bare `safeTransfer` reverts the whole call, and the members' half of that token reverts with it. The comment at lines 67-69 promises per-token isolation, but that covers only the ledger sync, not the transfers. The same coupling applies when a ledger's `sync` fails (line 70).

#### Impact

`StockPayouts` is immutable and ownerless, and both ledger addresses are set once in `initialize` with no setter. Only the issuer lifting the block, or an upgrade of the splitter, releases the funds. Until then members receive none of that token's harvests.

Every other token in the same call reverts with it, until someone calls `distribute` with a list that leaves the refused token out.

#### Recommendation

Isolate each ledger's leg: wrap each transfer in a try or low-level call, park a refused leg in a per-ledger pending balance with a permissionless retry, and still sync and pay the healthy ledger.

#### Team

The splitter delivers each ledger’s half independently and parks a failed leg for retry. The auditor accepted the fix and recorded two non-blocking observations about pending balance reads and issuer-side losses.

PR #170 · Patch 733fcb0 · Patch fd6cbee · Merge 9088fb2

### L-02 | Low | Fixed | Fixed 0.1 gwei L2 gas bid can make bridge tickets miss auto-redeem

*Source issue #5*

#### Affected code

* `script/ethereum/UpgradeOLYAuctionGuildBridge.s.sol`, GAS_PRICE_BID, bridge()
* `src/OLYAuction.sol`, bridgeToGuild()
* `src/robinhood/guild/OLYGuild.sol`, startIssuance()

#### Description

`UpgradeOLYAuctionGuildBridge.bridge` hard-codes `GAS_PRICE_BID = 0.1 gwei`. It uses that bid for both the 300M Guild ticket and the 100M discount-window ticket, without reading Robinhood Chain's base fee.

The script's comment puts that base fee at 0.02 gwei. That is the chain's minimum (`ArbGasInfo.getMinimumGasPrice()` returns 0.02 gwei), but the live base fee is often far above the 0.1 gwei bid. Sampling one block in every 1,000 across August and September 2026 (52,338 blocks) shows:

- **August:** above the bid in 7.3% of sampled blocks, peaking at 3.35 gwei (block 51,216,563, 31 August).
- **September:** above the bid in 37.7% of sampled blocks, peaking at 10.62 gwei (block 54,658,671, 4 September), about 106 times the bid.
- **29 August to 12 September:** every sampled block was above the bid, for 13.3 days in a row, longer than a ticket's 7-day lifetime.

The minimum stayed at 0.02 gwei throughout, so these are demand-driven base fees, not a raised floor. A retryable ticket whose bid is below the L2 base fee when it is created on Robinhood Chain skips auto-redeem.

`OLYAuction.bridgeToGuild` books the amount in `bridgedTo` and `bridgedToGuild` at submission, under a hard cap, so the owner cannot send again.

#### Impact

From 29 August to 12 September 2026, any ticket sent with the script's bid would have missed auto-redeem. The launch then depends on a manual redeem within the ticket's 7-day lifetime, which the script header and `DEPLOYMENTS.md` step 2 ask for. If it is missed, the OLY stays locked in the Ethereum gateway escrow, and `bridgeToGuild` has already counted it against the cap, so it cannot be sent again:

- **300M Guild ticket:** `startIssuance` cannot pass its budget check, so epoch one never starts and the Guild Mint stays open.
- **100M window ticket:** the window has no stock, so `openWindow` reverts.

#### Recommendation

Size the bid from a fresh Robinhood Chain base-fee read plus a margin, and log the ticket id. Unspent gas is refunded, so a high bid is cheap: 20 gwei, above the observed 10.6 gwei peak, costs 0.006 ETH at the 300,000 gas limit.

#### Team

The bridge script raises the L2 gas bid floor to 20 gwei, uses a live base-fee margin when configured, and logs the expected ticket sequence number. The auditor accepted the patch and noted that printed quotes should be generated close to execution.

PR #171 · Patch 8bdeba1 · Merge 6f0b897

### L-03 | Low | Fixed | `setSchedule` lets epoch one cut the public price curve short

*Source issue #6*

#### Affected code

* `src/robinhood/guild/GuildMint.sol`, setSchedule()
* `src/robinhood/guild/OLYGuild.sol`, startIssuance()

#### Description

`GuildMint.setSchedule` bounds `publicStart` only by `whitelistStart < publicStart < whitelistStart + FOUNDING_PERIOD` (L88-L91). It ignores how long each phase needs:

- **Price curve cut short.**
  - `setSchedule` does not require the 12-hour price curve to end before the 7-day mark, so `setSchedule(T, T + 7 days - 1 hour, root)` is accepted.
  - If the budget is on hand, anyone can call `startIssuance` at T + 7 days. That closes the sale after one hour of the public phase, at about 7.358 ETH.
- **One-second whitelist.** `publicStart = whitelistStart + 1` is accepted, which gives whitelisted wallets one second to use their 0.15 ETH price.

The published launch rules do not prevent this. The whitepaper gives the owner one scheduling rule, that the public phase "must open within those seven days" (`OLYGuild-Whitepaper.md:127-128`, repeated at `:378`). `DEPLOYMENTS.md:182` and the deploy script's launch steps (`DeployGuild.s.sol:251`) give the same rule. The same whitepaper promises that the public price "falls in a straight line to 0.3 ETH over 12 hours, then stays at 0.3 ETH until sold out or the sale closes" (`OLYGuild-Whitepaper.md:114`).

The contract enforces the first rule but not the second promise. Any `publicStart` later than `whitelistStart + 6.5 days` satisfies the published rule and still cuts the curve. For example, an owner who opens the public phase on day 6.75 satisfies the published scheduling rule, and the sale closes 6 hours into the public phase at about 4.15 ETH.

#### Impact

The promised fall to 0.3 ETH never happens: in the 1-hour example the sale closes at about 7.358 ETH. Buyers waiting for the lower price are shut out, and unsold founding Seats are never minted. A one-second whitelist removes the 0.15 ETH price for every listed wallet. This needs a poorly chosen schedule, but the contract does not catch it, and once the whitelist opens only an upgrade can change it.

#### Recommendation

Require `_publicStart + DUTCH_DURATION <= _whitelistStart + guild.FOUNDING_PERIOD()` and a minimum whitelist length.

#### Team

The schedule requires a whitelist phase of at least 24 hours and room for the full public price curve within the founding period.

PR #172 · Patch fab1360 · Merge 1efbef5

### L-04 | Low | Fixed | Resolution fee is floored at every step and charges less than the documented formula

*Source issue #8*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, _pressureBps(), retireBranch()
* `src/robinhood/guild/libs/GuildMath.sol`, resolutionFeeBps()

#### Description

The whitepaper defines the surcharge as `(60% − base) × min(1, p ÷ 10%)²` (`OLYGuild-Whitepaper.md:260-261`). The code computes it in three steps, each rounding down in the leaver's favour:
- `_pressureBps` floors the exit pressure to whole basis points.
- `GuildMath.resolutionFeeBps` squares that floored value and floors the surcharge again:

```solidity
function resolutionFeeBps(uint256 pressureBps, uint256 baseBps) internal pure returns (uint256) {
    uint256 p = pressureBps > FEE_SATURATION_BPS ? FEE_SATURATION_BPS : pressureBps;
    return baseBps + ((FEE_CEIL_BPS - baseBps) * p * p) / (FEE_SATURATION_BPS * FEE_SATURATION_BPS);
}
```

- `retireBranch` floors the fee in OLY.

Losing up to 1 bps of pressure before squaring costs up to `2 × (6000 − base) × p / 1000²` bps of fee, about 11 bps at the 4% base just below saturation.

Example, at the 4% base, with 332 branches retired this week from a pool of 3,335:
- The next retirement makes the exact pressure 333 / 3,335 = 998.50 bps. The code uses 998 bps.
- The documented fee is 5,983.22 bps. The code charges 5,977 bps.

#### Impact

A leaver with a 1,000,000 OLY slice pays 597,700 OLY instead of 598,322 OLY and keeps 622 OLY: 311 OLY that should be burned and 311 OLY that should go to the remaining branches. The gap is at most about 12 bps of the slice, and it is largest under high exit pressure, when the largest exits happen.

#### Recommendation

Compute the fee in one full-precision step and round up: keep the pressure as a 1e18-scaled ratio, compute the surcharge with `Math.mulDiv(..., Math.Rounding.Ceil)`, and charge the fee in OLY with `Math.Rounding.Ceil`. If the quoted fee must stay in whole bps for `maxFeeBps`, round it up.

#### Team

The fee is calculated from the full-precision exit-pressure ratio and rounded up when charging OLY. The auditor confirmed the fix and noted that the basis-point event quote is rounded up.

PR #173 · Patch 445f594 · Merge 85642b3

### L-05 | Low | Acknowledged | Discount window counts sequencer downtime as unsold time

*Source issue #11*

#### Affected code

* `src/robinhood/guild/DiscountWindow.sol`, currentLotPrice(), openWindow(), isOpen(), buy()

#### Description

`DiscountWindow.currentLotPrice` decays from `windowStart` on wall-clock time, and `isOpen` closes the window 24 hours after `windowStart`. Neither checks that blocks were being produced, so a sequencer halt counts as hours in which no member wanted to buy. `paused` is an owner flag with no link to sequencer state.

This has two effects:
- **Lots sell at the decayed price.** With the published 0.36 ETH opening, the 0.12 ETH floor and the 4-hour half-life, a 14-hour halt right after the opening drops the lot price to 0.1412 ETH. The first buyers after the restart take all 40 lots (8 Seats × 5 lots) in one block.
- **A halt through the close resets the next opening.** The window ends with `firstSalePrice == 0`, and `openWindow` treats it as a window the market rejected:

```solidity
} else {
    // The last window sold nothing: carry on from where its price closed.
    startPrice = GuildMath.halvingDecay(windowStartPrice, floorPrice, DURATION, HALF_LIFE);
}
```

The next window then opens at 0.12375 ETH. With one sale an hour into the first window, it would open at 4 × 0.3218 = 1.287 ETH.

This is a separate issue from #2, which covers `BranchAuction` only. `DiscountWindow` has its own price clock, so fixing `BranchAuction` leaves this one open. It needs its own fix.

#### Impact

In the 14-hour example the 40 lots bring 5.65 ETH instead of 12.87 ETH (all bought an hour in), 7.22 ETH less for the router's vault, Buy & Burn and genesis legs. A halt through the close offers the next 40 lots about ten times lower, and every later window inherits that through the 4× rule. A window is open only 24 hours every 28 days, so a long halt has to coincide with it.

#### Recommendation

Move `windowStart` forward by the recorded downtime plus a grace period, so `currentLotPrice` and the close skip it. In `openWindow`, when the previous window had no first sale because of downtime, reuse its `windowStartPrice` instead of the decayed close.

#### Team

The team documented that the Discount Window can decay or close during a chain halt. The window clock still uses elapsed wall-clock time.

PR #177 · Patch 17b6fb9 · Merge 51fc147

### L-06 | Low | Acknowledged | Founding Dutch auction price keeps falling while the sequencer is down

*Source issue #12*

#### Affected code

* `src/robinhood/guild/GuildMint.sol`, currentPublicPrice(), mintWhitelist(), mintPublic(), setSchedule()

#### Description

`GuildMint.currentPublicPrice` falls in a straight line from `publicStart` on wall-clock time, from 8 ETH to 0.3 ETH over 12 hours, about 0.64 ETH per hour. During a sequencer halt nobody can mint, but the price keeps falling, and the first transactions ordered after the restart pay the lower price.

The whitelist phase also ends on the wall clock, at `publicStart`. A halt across `publicStart` takes the last whitelist hours away from every wallet that has not minted yet.

The owner cannot correct either: `setSchedule` reverts with `GuildMint__AlreadyOpen` once the whitelist has opened, and `GuildMint` has no pause.

Examples, at the deployed prices:
- **Halt from hour 3 to hour 6 of the public phase:** the price falls from 6.075 ETH to 4.15 ETH, and 100 Seats bought after the restart bring 415 ETH instead of 607.5 ETH.
- **Halt from 1 hour before to 1 hour after `publicStart`:** a whitelisted wallet's `mintWhitelist` reverts with `GuildMint__NotOpen`, and it pays the 7.358 ETH public price instead of 0.15 ETH.

This is a separate issue from #2, which covers `BranchAuction` only. `GuildMint` has its own price clock, so fixing `BranchAuction` leaves this one open. It needs its own fix.

#### Impact

The vault, Buy & Burn and genesis receive 1.925 ETH less for every Seat sold in the restart burst, 192.5 ETH on 100 Seats, and the discount goes to whoever the sequencer orders first. Whitelisted wallets that had not minted lose the 0.15 ETH price. The Dutch phase runs once, for 12 hours, so a multi-hour halt has to fall inside it.

#### Recommendation

Count only the time the chain was up. Read a sequencer-uptime feed if Robinhood Chain offers one. Otherwise, add a bounded guardian function that moves `publicStart`, and with it the whitelist end, forward by the downtime plus a grace period.

#### Team

The team documented that the founding Dutch price can fall while the chain is halted. The founding sale still uses its existing wall-clock schedule.

PR #177 · Patch 17b6fb9 · Merge 51fc147

### L-07 | Low | Fixed | `setSchedule` accepts a zero or wrong Merkle root, and the root locks before anyone can find out

*Source issue #14*

#### Affected code

* `src/robinhood/guild/GuildMint.sol`, setSchedule(), mintWhitelist()
* `script/robinhood/DeployGuild.s.sol`, launch step 1
* `DEPLOYMENTS.md`, launch step 1

#### Description

`GuildMint.setSchedule` stores any `_merkleRoot`, `bytes32(0)` included. It checks only the two timestamps. Once `whitelistStart` passes, the lock makes every later call revert with `GuildMint__AlreadyOpen`, so the root can no longer change:

```solidity
// src/robinhood/guild/GuildMint.sol:86-94
function setSchedule(uint64 _whitelistStart, uint64 _publicStart, bytes32 _merkleRoot) external onlyOwner {
    if (whitelistStart != 0 && block.timestamp >= whitelistStart) revert GuildMint__AlreadyOpen();
    ...
    merkleRoot = _merkleRoot;
```

`mintWhitelist` checks each proof against that stored root. If the root is zero, or was built from a different list or leaf encoding than the proofs the front end serves, every call reverts with `GuildMint__NotWhitelisted` for the whole whitelist phase.

The lock and the failure fall in the wrong order. A whitelist mint is the first thing that would reveal a bad root, and none can happen before `whitelistStart`. By the time the first one fails, the root is already locked.

Nothing else catches the mistake either:
- The launch procedure is a hand-typed owner call. The deploy script prints `sale.setSchedule(whitelistStart, publicStart, merkleRoot)` as launch step 1 (`DeployGuild.s.sol:251`, repeated in `DEPLOYMENTS.md:182`). Neither has a step that checks a real proof against the root.
- `bytes32(0)` is the root the project's own test helper passes whenever a test needs a schedule (`GuildBase.t.sol:182`, through `_schedule`). A launch script built from the tests carries the zero root forward, and nothing on chain refuses it.

#### Impact

The whitepaper promises every whitelisted wallet, OG Mint Phase wallets included, one founding Seat at 0.15 ETH (`OLYGuild-Whitepaper.md:113`, `:120`). With a bad root none of them can claim it, so each listed wallet that still wants a Seat pays at least 0.3 ETH in the public phase, and up to 8 ETH early in the curve. The root is locked by then, so only an upgrade of `GuildMint` can restore the whitelist, and part of the phase is lost before the upgrade ships. This needs a wrong root from the trusted owner, but nothing on chain, in the launch steps or in the tests guards against one.

#### Recommendation

Reject a zero root in `setSchedule`, and add a separate setter that lets the owner replace the root until the first successful whitelist mint, tracked with one `bool` from `__gap`. Keep the schedule timestamps locked as they are. Before `whitelistStart`, verify a served proof against `merkleRoot()` read back from the chain, because `mintWhitelist` reverts with `GuildMint__NotOpen` before it reaches the proof check until the whitelist opens.

#### Team

The mint rejects a zero root and lets the owner correct the root until the first successful whitelist mint. A public proof-check view supports checks before opening. The auditor accepted the patch and noted that the first successful mint still locks the root.

PR #178 · Patch c497201 · Merge 9e0724c

### I-01 | Informational | Acknowledged | Every fee-paying retirement restarts the release window for all pending fees

*Source issue #4*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, retireBranch(), _release(), _releasable()

#### Description

`OLYGuild.retireBranch` sets `releaseEnd = block.timestamp + RELEASE_PERIOD` for the whole of `releasePending` on every retirement that redistributes anything:

```solidity
} else if (redistributed != 0) {
    releasePending += redistributed * ACC_PRECISION;
    releaseEnd = block.timestamp + RELEASE_PERIOD;
    lastRelease = block.timestamp;
}
```

That includes earlier fees that were part-way through their own 7 days, and a fee of 2 wei is enough to trigger it.

Example:
1. A 100,000-OLY redistributed fee starts streaming on day 0.
2. On day 3.5, any fee-paying retirement restarts the window. The unreleased 50,000 OLY is spread out to day 10.5.
3. A member who exits on day 7 has received 75% of their share of the first fee instead of all of it.

The rest goes to the branches held afterwards, including new entrants. While retirements continue, the stream never completes.

The NatSpec describes the pooled restart. The whitepaper does not: it says the fee "is paid out evenly over the next 7 days, so a branch shares in it only for the time it is held during those days" (`OLYGuild-Whitepaper.md:280-283`).

#### Impact

Members who leave after 7 days receive less of a fee than the whitepaper describes. The rest goes to the branches that stay, including new entrants. No OLY leaves the Guild. The code matches its NatSpec, so this is a whitepaper mismatch rather than a code defect.

#### Recommendation

Align the whitepaper with the pooled release, or stream each fee on its own 7-day schedule, for example with a per-second rate and day-bucketed expiries.

#### Team

The team retained the pooled release and documented that a fee-paying retirement restarts its seven-day release. PR #180 also updates the related timing explanation for new branches.

PR #175 · Patch caa3a2f · Merge 38a0e40 · PR #180 · Patch 36ca9a5 · Merge 323d02c

### I-02 | Informational | Fixed | Branch daily cap uses a hidden day index that is not a UTC day

*Source issue #7*

#### Affected code

* `src/robinhood/guild/BranchAuction.sol`, buyBranch(), boughtOnDay

#### Description

`BranchAuction.buyBranch` counts the 3-branches-per-Seat daily cap by `(block.timestamp - activatedAt) / 1 days`. Its day therefore rolls over at the activation time, not at midnight UTC. The Seat auction's daily limit and the exit-pressure days are UTC days, while `boughtOnDay` is documented only as a "day index".

Example, with activation at 18:00 UTC:
- A Seat that buys 3 branches at 23:00 UTC is refused with `BranchAuction__DailyLimit` at 01:00 UTC the next day, and stays refused until 18:00.
- A page that reads `boughtOnDay(block.timestamp / 1 days, id)` sees 0 bought.
- No view returns the quota left.

#### Impact

Members and front ends that assume a UTC day see buys refused that they expect to succeed, and read a quota of 0 bought when the cap is already used.

#### Recommendation

Add a `branchesLeftToday(nftId)` view that uses the same index, or key the cap on `block.timestamp / 1 days` and document it.

#### Team

The daily cap now uses UTC days and a new view reports a Seat’s remaining capacity for the current UTC day. The auditor noted that one auction session can cross the daily reset.

PR #169 · Patch bb0f3e9 · Merge 3e014e4

### I-03 | Informational | Acknowledged | Soulbound Seats can still be sold by selling control of the contract that holds them

*Source issue #13*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, _update(), mintNft(), retireBranch(), payeeOf()
* `src/robinhood/guild/GuildMint.sol`, _mintOne()
* `src/robinhood/guild/GuildSeatAuction.sol`, buyNft()

#### Description

`OLYGuild._update` blocks every owner-to-owner transfer, but only the token is soulbound:

```solidity
function _update(address to, uint256 tokenId, address auth) internal override returns (address from) {
    from = _ownerOf(tokenId);
    if (from != address(0) && to != address(0)) revert OLYGuild__Soulbound();
    return super._update(to, tokenId, auth);
}
```

- `mintNft` uses `_safeMint`, which accepts any contract that implements `IERC721Receiver`. `GuildMint` and `GuildSeatAuction.buyNft` mint to `msg.sender` without restricting it to an externally owned account.
- Every member right follows the holder address. `retireBranch`, `BranchAuction.buyBranch` and `DiscountWindow.buy` check `ownerOf(nftId) == msg.sender`, and `GuildPayouts` pays `payeeOf`.

A member who mints through a Safe, an ownable wallet or an ERC-6551 account can therefore sell the Seat, with its ledger, branches and payout rights, by handing over control of that holder. The token never moves, so `_update` never runs.

The whitepaper says Seats "cannot be transferred, sold or approved to anyone" and that there is "no secondary market" (`OLYGuild-Whitepaper.md:142-143`, `:421`).

Example:
1. A seller mints a founding Seat into an ownable wallet. After 30 days of issuance its ledger holds 898,675 OLY, and a direct `transferFrom` reverts with `OLYGuild__Soulbound`.
2. The seller hands control of the wallet to a buyer for 2 ETH and can no longer act.
3. The buyer retires the branch through the wallet and receives 742,036 OLY.

#### Impact

Seats trade with their ledgers, branches and payout claims, contrary to the documented design. Buyers take on counterparty risk the protocol says does not exist: a seller who keeps a hidden signer, module or upgrade key on the holder can take the Seat back or drain its ledger after the sale. The 3-per-wallet founding cap also stops binding the real owner, who can mint through any number of holder contracts. No other member loses funds.

#### Recommendation

If Seats must stay with one person, restrict founding and Seat-auction mints to externally owned callers (for example `msg.sender == tx.origin`), noting that this excludes smart-contract wallets and does not bind EIP-7702 accounts. Otherwise, state in the whitepaper that soulbinding covers the token only, and that control of a contract holder, and with it the Seat, can change hands.

#### Team

The team retained smart-contract wallet support and clarified that soulbinding restricts transfer of the token. Control of the wallet holding it can still change.

PR #176 · Patch 20fda63 · Merge 6cc8d72

### I-04 | Informational | Fixed | Detailed whitepaper says the auction pool is never burned

*Source issue #15*

#### Affected code

* `src/OLYAuction.sol`, retire(), releaseAbandonedReserves()
* `Whitepaper-Detailed.md`, 9.4, 13.4

#### Description

`OLYAuction.retire` burns every unreserved OLY in the pool: about 600M, once the Guild's 400M is bridged. `releaseAbandonedReserves` also burns released reserves after retire. `Whitepaper-Detailed.md` still says the opposite:
- 9.4: "Undistributed pool tokens are never burned"
- 13.4: the auction pool is not burned.

Section 9.4 is also out of date on two points:
- It says `releaseAbandonedReserves` returns a round's unclaimed OLY "back to the pool" (L714). After `retire`, the code burns the leftover.
- It says later `claim()` calls on that round "return zero" (L715). A late claim reverts with `OLYAuction__NothingToClaim`.

#### Impact

The newer Guild whitepaper describes the burn the code performs, so the two published documents disagree about what happens to the 600M.

#### Recommendation

Update 9.4 and 13.4 of `Whitepaper-Detailed.md` to describe the retire flow, the burn of released reserves and the reverting late claim.

#### Team

The detailed whitepaper now describes asset retirement, the handling of released reserves, and claims after release.

PR #179 · Patch 94b4062 · Merge d52b8a3

### I-05 | Informational | Fixed | Whitepaper says a branch bought just before a retirement gets almost none of its fee

*Source issue #16*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, retireBranch(), addBranch(), mintNft(), _accrue()
* `OLYGuild-Whitepaper.md`, line 283

#### Description

`OLYGuild.retireBranch` streams the redistributed half of each fee to every live branch over 7 days. A new branch shares only in the part released after it is held, because `addBranch` and `mintNft` run `_accrue`, and so `_release`, before setting the new branch's debt. That matches:
- the NatSpec
- the first half of the whitepaper sentence: "a branch shares in it only for the time it is held during those days".

The same sentence then says "a branch bought just before a retirement gets almost none of it" (`OLYGuild-Whitepaper.md:283`). In fact such a branch is held for the whole stream and takes a full per-branch share: about 90 OLY of a 90,000-OLY redistributed half shared by 1,000 branches.

#### Impact

The whitepaper misdescribes what a new branch receives: a branch bought just before a retirement takes a full per-branch share of the stream, not almost none of it.

#### Recommendation

Correct the whitepaper clause to say that branches share the stream from the moment they are held.

#### Team

The whitepaper now explains that branches share the fee stream from the time they are held. The auditor confirmed this update alongside the stacked documentation changes.

PR #180 · Patch 36ca9a5 · Merge 323d02c

### I-06 | Informational | Fixed | Burning released reserves emits the same event as returning them

*Source issue #17*

#### Affected code

* `src/OLYAuction.sol`, releaseAbandonedReserves(), retire()

#### Description

After `retire`, `OLYAuction.releaseAbandonedReserves` burns the leftover OLY but emits the same `AbandonedReservesReleased(cycle, leftover)` it emits when the OLY goes back to the pool. `Retired(burned)` counts only what was burned at retire time.

#### Impact

An indexer that sums `Retired.burned`, or reads `AbandonedReservesReleased` as a return to the pool, under-reports the OLY burned and over-reports the pool of a contract that can never auction again.

#### Recommendation

When the leftover is burned, emit a distinct event, or add a `burned` flag to `AbandonedReservesReleased`.

#### Team

Releasing abandoned reserves after retirement emits a separate burn event. Releases before retirement keep the existing release event.

PR #181 · Patch 613b93e · Merge 028bbe4

### I-07 | Informational | Fixed | Branch price view quotes a price for a sold-out session

*Source issue #18*

#### Affected code

* `src/robinhood/guild/BranchAuction.sol`, currentPrice(), buyBranch(), remainingInSession()

#### Description

`BranchAuction.currentPrice` returns `_priceAt` for the current session without the sold-out check that `buyBranch` applies. `buyBranch` reverts with `BranchAuction__SessionSoldOut` once `soldInSession >= supply`.

#### Impact

After a session's 20 branches (40 on day one) are sold, `remainingInSession` reports 0, but `currentPrice` keeps showing a falling price for branches that cannot be bought. The next session then opens at twice the last sale, well above the price that was shown.

#### Recommendation

Return 0 or revert when `remainingInSession` is 0, or return the next session's opening price.

#### Team

A sold-out branch session quotes the next session’s opening price.

PR #182 · Patch 59a66f6 · Merge 33be9c5

### I-08 | Informational | Fixed | `currentLotPrice` shows the floor price outside an open window

*Source issue #20*

#### Affected code

* `src/robinhood/guild/DiscountWindow.sol`, currentLotPrice(), openWindow()

#### Description

`DiscountWindow.currentLotPrice` decays from `windowStart` whether or not a window is open, so outside a window it shows the wrong price:
- **Before the first window**, `windowStart` is 0, so the view returns the 0.12 ETH floor, while the first window will open at the published 0.36 ETH.
- **After a window closes**, the view keeps falling toward the floor, although the next window opens at 4× the last first sale. With a first sale of 0.3 ETH, the next window opens at 1.2 ETH while the page shows about 0.12 ETH, ten times less.

#### Impact

Buyers who set `maxPrice` from that figure see their buy revert.

#### Recommendation

While no window is open, return the price the next window will open at (`windowStartPrice` while `windowId == 0`), or revert with `DiscountWindow__NotOpen`.

#### Team

Between windows, the price view returns the opening price computed for the next window. Opening the window uses the same calculation.

PR #183 · Patch fa7da55 · Merge f257e1f

### I-09 | Informational | Fixed | `isOpen` reports an open window while purchases revert

*Source issue #21*

#### Affected code

* `src/robinhood/guild/DiscountWindow.sol`, isOpen(), buy(), currentLotPrice()

#### Description

`DiscountWindow.isOpen` decides from `windowId` and time alone. `buy` also reverts when the window is `paused` or `lotsRemaining` is 0, and `currentLotPrice` keeps quoting a price in those states.

If the owner pauses during an open window, or the 40 lots sell out before the 24 hours end, the views the Guild page uses still show an open window and a live lot price. `paused` and `lotsRemaining` are public and `PausedSet` is emitted, but a page built on `isOpen` shows neither.

#### Impact

Members send buys that revert and waste gas.

#### Recommendation

Add a `canBuy` view returning `!paused && lotsRemaining != 0 && isOpen()` and use it for display, keeping `isOpen` for the time check in `buy`.

#### Team

The new availability view reflects whether the window is open, unpaused, and has lots left to buy. The time-window view retains its original purpose.

PR #184 · Patch cd22e68 · Merge d44be4f

### I-10 | Informational | Fixed | Guild Seats return an empty token URI

*Source issue #22*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, OLYGuild

#### Description

`OLYGuild` inherits `ERC721Upgradeable` and advertises `IERC721Metadata`, but it overrides neither `_baseURI` nor `tokenURI`. `tokenURI` therefore returns an empty string for every live Guild Seat.

#### Impact

Wallets and explorers show the Seats with no metadata.

#### Recommendation

Override `_baseURI` or `tokenURI` to return the Seat metadata (or on-chain JSON with branches and ledger), or stop advertising `IERC721Metadata`.

#### Team

The owner can configure a base metadata URI for Seats. Updating it emits a collection metadata refresh event. Display depends on deployment configuring a live URI.

PR #189 · Patch 777b438 · Merge fd4810d

### I-11 | Informational | Fixed | `currentDailyRate` reports a positive rate while nothing is issued

*Source issue #23*

#### Affected code

* `src/robinhood/guild/OLYGuild.sol`, currentDailyRate(), _clockNow(), totalIssued()

#### Description

`OLYGuild.currentDailyRate` returns `GuildMath.dailyRateAt(_clockNow())`. It reports a rate even when nothing issues:
- **Before epoch one**, `_clockNow` is 0, so the view reports the launch rate of about 304,000 OLY per day.
- **While every branch is retired**, the clock is frozen, so it reports the paused curve's rate, although `_accrue` issues nothing.

Its NatSpec calls it the current issuance rate, and its twin `totalIssued` returns 0 before epoch one.

#### Impact

The Guild page and integrators show a non-zero rate when the real one is 0.

#### Recommendation

Return 0 when `epochOne == 0` or `totalBranches == 0`, or document the value as the rate the next branch would earn.

#### Team

The daily issuance rate returns zero before epoch one and when there are no live branches.

PR #185 · Patch e0e8733 · Merge 745fb72

### I-12 | Informational | Fixed | Mint views ignore whether the public sale is open

*Source issue #24*

#### Affected code

* `src/robinhood/guild/GuildMint.sol`, mintableBy(), currentPublicPrice(), mintPublic()

#### Description

`GuildMint.mintableBy` and `currentPublicPrice` do not apply the full gate that `mintPublic` uses:
- `mintableBy` ignores whether the public phase has started. During the whitelist phase, `mintableBy(alice)` returns `min(3, 1000 − lastNftId) = 3` while `mintPublic(3)` reverts with `GuildMint__NotOpen`.
- `currentPublicPrice` ignores both gates. After epoch one it still returns 0.3 ETH while every mint reverts.

#### Impact

The Guild page offers mints that cannot execute.

#### Recommendation

Keep `mintableBy` as the wallet-cap view, because the same cap applies to `mintWhitelist`, and state in its NatSpec that it does not check the sale phase. Add a view such as `publicMintOpen()` returning `publicStart != 0 && block.timestamp >= publicStart && !guild.issuanceStarted()`, and have the Guild page use it before offering a public mint. Document that `currentPublicPrice` returns the start price before the public phase and the end price after the sale closes.

#### Team

A separate public-sale view uses the same gate as the mint entry point. NatSpec distinguishes sale availability from the wallet-cap and price views.

PR #186 · Patch b04d561 · Merge 2965c12

### I-13 | Informational | Fixed | Router initializer sets V2 and genesis without their events

*Source issue #25*

#### Affected code

* `src/robinhood/guild/GuildEthRouter.sol`, initialize(), setBuyBurnV2(), setGenesis()

#### Description

`GuildEthRouter.initialize` writes `buyBurnV2` and `genesis` with no event. The only other writers, `setBuyBurnV2` and `setGenesis`, emit `BuyBurnV2Set` and `GenesisChanged`.

#### Impact

Indexers that follow those events never learn the initial genesis, on every deployment. The deploy script initializes the router with `_buyBurnV2` set to zero, so `BuyBurnV2Set` is only missed if a future deployment passes a non-zero address.

#### Recommendation

In `initialize`, emit `BuyBurnV2Set(_buyBurnV2)` when it is non-zero, and `GenesisChanged(address(0), _genesis)`.

#### Team

Initialization emits the genesis wallet event and emits the Buy & Burn V2 event when V2 is configured.

PR #187 · Patch 6317c74 · Merge fbbc956

### I-14 | Informational | Fixed | Retire leaves `nextCycleTimestamp` pointing at a round that cannot start

*Source issue #26*

#### Affected code

* `src/OLYAuction.sol`, retire(), initialize(), startDistribution(), skipCycle()

#### Description

`retire` sets `retired = true` but leaves `nextCycleTimestamp` at the date of the next round, although `startDistribution` and `skipCycle` now revert with `OLYAuction__Retired`. The contract already uses `type(uint40).max` as its "no round can start" value at initialization.

#### Impact

Users, front ends and the indexer that read `nextCycleTimestamp` are told that a next OLY auction is scheduled for a pool that has been burned and can never run again.

#### Recommendation

In `retire`, set `nextCycleTimestamp = type(uint40).max`. Also make `initializeFirstCycle` revert with `OLYAuction__Retired` when `retired` is set, because that value is its only guard and the launch manager could otherwise schedule a first cycle on a retired auction.

#### Team

Retirement clears the next auction round from the schedule and prevents first-cycle initialization after retirement.

PR #188 · Patch fc9be34 · Merge c51d73e
