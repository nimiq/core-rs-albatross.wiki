We distinguish between validators, stakers, and slots in our algorithm.

## Validator
A validator refers to an entity that owns a BLS key and participates in the consensus algorithm.
One validator can be composed of multiple [stakers](#Staker).

## Staker
A staker is an address that staked a certain amount of Nimiq.
Each staker can also set it's corresponding validator as well as an optional reward address.

## Slot
Our algorithm has a fixed amount of slots per epoch. Each slot corresponds to one vote in the PBFT processes.
In each macro block, the validator selection algorithm fills the slots for the next epoch.
During this procedure, stakers are drawn based on a random seed and assigned to the slots.
A single staker may thus be assigned to multiple slots.

The graphic below shows how slots relate to stakes and validators. In the example we have two
validators that produce blocks for 5 stakes distributed over a total of 16 slots. Validator #0
produces blocks for staker #0 (slots 0 - 2) and staker #1 (slots 3 to 9). Validator #2 works
similarly.

```plain
                     +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
             Slots   | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
                     +---+---+-------+---+---+---+---+---+-----------+---+---+-------+
        StakeSlots   | Staker #0 |        Staker #1          | 3 |   Staker #4   | 5 |
       (addresses)   | SlotBand  |        SlotBand           |   |   SlotBand    |   |
                     +-----------+---------------------------+-------------------+---+
    ValidatorSlots   |             Validator #0                  |    Validator #1   |
         (pubkeys)   |             SlotBand                      |    SlotBand       |
                     +-------------------------------------------+-------------------+
```