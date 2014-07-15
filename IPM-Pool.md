# Investor Public Mining (IPM) Pool.

IPM defines a fair way of balancing the interests of miners, investors, developers, and users.

It is reasonable to think of the IPM Pool as the opposite of most mining pools. Rather than miners minting currency to exchange for BTC, the IPM pool consists of investors turning BTC in to BTM by cooperatively hiring mining rigs to support the network. This has multiple benefits for all Bitmark parties, and allows Investors to acquire Bitmarks fairly at a price close to that of production.

## Benefits
* **Relatively fast and relative stable network**: The hashrate contributed by the IPM pool keeps the network relatively fast and relatively stable, even when multipools hop on and off the bitmark network, since 35% of the target network hashrate is provided by the IPM pool.
* **Decreased effects from unfair actors**: If any unfair miner with a lot of hashing power joins the network to drive up the difficulty and then leaves,  the honest miners know that the IPM pool will contribute 35% of the required hashing power to keep the network moving reasonably quickly, as the IPM pool has a variable hashrate compared to the honest miners hashrate which is a fixed resource.
* **Increased Network Security**: The presence of the IPM pools ensures a portion of the network hashing power is always with an honest node, additionally honest miners are encouraged and rewarded fairly by being part of a network with an IPM pool. This helps mitigate against 51% attacks and creates a more secure network for all parties.
* **Decreased Price Volatility**: Investors can acquire a fair percentage of the available daily BTM at a cost near that of production, their actions encourage honest miners who believe in Bitmark and see some value in holding it. These two factors work together to reduce downward pressure on the markets, and keep the price from drifting too far for the production cost.
* **Stable Development**: 5% of the bitmarks minted by the mining pool go to the Bitmark Foundation to support long term development of Bitmark. This increases the stability of Bitmark as a project, encourages the earned value of Bitmark, and secures the investment made by all parties.
* **Natural Growth**: Natural growth in all areas of Bitmark is encouraged by the presence of the IPM Pool, as it unifies the efforts of miners, investors, and developers so that they all support each other fairly, with no single party able to acquire an unfair advantage.
* **Encouraged Adoption**: The combined benefits of the IPM Pool encourages adoption, users have the knowledge that investors believe in the currency they are using, that a fair percentage of the new Bitmarks generated daily are bought at near production cost which gives them faith that the exchange rate of the currency is reasonable and not manipulated, the network is kept relatively fast secure and stable making it particularly suited to a daily transaction network, user focussed development is always active and fairly funded.

### How many Bitmarks can the IPM pool mine per day?
The target block time for the Bitmark network is 120 seconds, this equates to 720 Blocks per day.
During the first [block reward period](https://github.com/project-bitmark/bitmark/wiki#block-reward--currency-supply-20-bitmarks) 20 new coins are minted with each block. This totals 14,400 BTM per day.

The maximum IPM Pool hashrate is currently set at 35% of the required network hashrate.

The IPM Pool therefore can mint a maximum of roughly 5040 BTM per day, some variance is to be expected as total network hashrate may rise or fall during the day.

### How does the investment system work?
Investments are defined as BTC transactions, each individual investor may have multiple active investments.

Each investment is associated with a Bitmark address specified by the investor, BTM payouts are automatically sent to the Bitmark address.

Investments are queued in chronological order based on time confirmed, where two investments confirm at the same time they are queued according to time sent.

Investments are activated in order until the amount required to purchase the maximum daily hash rate has been met.

Hashrate is always purchased each day while there are available investments in the queue, there is no minimum hashrate for the IPM Pool as investment is entirely optional.

If a single investment is larger than the amount required to purchase the maximum hashrate, it is consumed once per day until zero.

Block Rewards take 721 confirmations to mature, therefore each days earned BTM and it's distribution will be reported shortly after the difficulty changes, and BTM payments will be automatically issued the following day.

5% of the BTM minted each day is sent to the Bitmark Foundation to support consistent active development.

The remaining 95% is distributed proportionally between the currently active investments.

Running at the maximum allowed hashrate roughly 5040 BTM will be minted by the IPM Pool each day. This will generate 252 BTM for the Bitmark Foundation, and 4788 BTM to the active investments.

### How is the IPM Pool maximum hashrate calculated?
Bitmark changes difficulty every 720 blocks (1 day). Difficulty defines the required hashrate for blocks to be generated _on average_ at the target speed of 120 seconds.

The required hashrate for the Bitmark network can be calculated using the following formula:

    difficulty*2^32/120 = required-hashrate

For a difficulty of 52.9028 we can calculate that the required hashrate as follows:

    (52.9028*(2^32))/120 = 1,893,464,965.56 (1.893GH/s)

The maximum IPM Pool hashrate is currently set at 35% of the required network hashrate. In this example it would be 662MH/s (662,712,737.945).

### Q