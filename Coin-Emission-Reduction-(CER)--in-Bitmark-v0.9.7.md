# Coin Emission Reduction / Modulation - (CEM v0.1 in Bitmark v0.9.7)

## Modulation

        1. the exertion of a modifying or controlling influence on something.
        2. variation in the strength, tone, or pitch of one's voice.

                (Definition from Oxford Languages & Google)

Bitmark's Coin Emission Modulation algorithm, version 1.0, or CEM v1, affects block reward by scaling one half of the nominal epoch reward by the quotient of current hash rate over peak hash rate, which we define as the emission scaling factor, or ESF.      ESF = current_hashrate / peak_hashrate

Block rewards are either the complete nominal amount for the era or are reduced (modulated) according to the ratio of present network hashrate compared to the preceding year's peak hashrate.
On a daily basis, (one day is defined as every 90 blocks per PoW algo), the CEM algo finds the highest hash rate out of the previous 365 days. This highest hash rate or _peak_hashrate_ is used as the denominator of the ESF quotient, and the previous day's average hash rate is defined as the _current_hashrate_ and used as the numerator of the ESF quotient. 
 If the current_hashrate is at or above the peak_hashrate, then the ESF quotient is unity, and the full epoch's block reward will be given; but if the current hash rate is below that peak hashrate, then part of the block reward gets reduced proportionately until a certain minimum. This minimum is 1/2 of the nominal block reward. At least one-half of the nominal reward will always be awarded in all blocks mined, regardless of hashrate.

We track a trailing 1 year time frame, and the highest hash rate peak in that 1-year time frame be used as the hashrate max-reward threshold, so the whole thing is dynamic, rather that statically hardcoded.  Since Bitmark is a multiple proof-of-work algo blockchain, (mPoW)  hash rate is tracked for each PoW algo, and set rewards set for each algo independently from the other algos. each PoW algo is independently monitored and rewarded. Emission thresholds and epoch rollovers may and most likely will, be reached at different times and block numbers for each algo, since hash rates will vary from algo to algo.

1) The intervals for calculating the current hash rate, per algorithm = 90 blocks
                720 blocks at 1 block / 2 minutes = 1440 minutes =  24 hours = 1 day
                720 block/day  /  8 algorithms = 90 blocks per algo per day

2) The interval for updating the reward based on the current hash rate (currently every block I think)

3) The interval for calculating the historical peak hash rate (1 year = 32,850 blocks = 90 blocks / day X 365 days )

## Definitions

### Block Reward
The number of new coins emitted or issued in a block

### Nominal Block Reward -

### Peak Hashrate
Highest hash rate observed during a period of time. We choose the average of one day ( 720 block for Bitmark make one day, and since there are 8 PoW algorithms working in parallel, each PoW algo contributes 90 blocks to these 720 daily blocks) as the curernt_hashrate data point,  with the peak hash rate selected from  period of 1 year ( 262,800 blocks )
Current Hashrate - The average hash rate of the just-completed 90 block long day (per algo).

### ESF
Emission Scaling Factor (**ESF**), formerly referred to as Subsidy Scaling Factor (**SSF**) (Perhaps we should use **ERF **or Emission Reduction Factor, to emphasize that we never have increased emission above original limits?) 

### Epoch or Era
Both terms refer to the number of blocks, which constitute a definite period of time, during the which a nominal block reward is in effect. Each era_s nominal block reward is defined by the original Bitmark block reward halving and quartering scheme.   In bitcoin, as in the original Bitmark scheme, each era always has the same number of blocks, since the block reward never varies during the era.   Under governance by CEM, however, an era may be lengthened by many blocks, because CEM may reduce the reward coins emitted in a day's blocks, thus delaying the completion of the emission corresponding to that era.

## Historical Notes
BitMark v0.9.6 was never released. It is a single PoW (SCrypt) version with Dark Gravity Wave difficulty regulation.
