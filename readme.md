# Alea Iacta Est
This is a multimedia project of creating a Table Top RPG designed for Simplicity and ease of expansion as well as easy adaptability into a Video Game Format

## Calculation Rules
This game runs off of whole numbers only. Decimals should not be used and any decimal should be **rounded down** to the nearest whole number.

## Terminonlogy
|Term|Usage|
|--|--|
|**Stat vs Total Stat**| A Stat is the value of the stat by itself while a Total Stat is the stat plus the Willpower points distributed to the stat |
|**Actor**| This is every character present in the story. They all have stats and can interact with each other with the difference being the Stat Types and the sides of battle. |
|**Attacker**| The Actor performing the attack |
|**Target**| The Actor being attacked |
|**Weapon Type**| This is the stat being used by the weapon |
|**Attack Type**| This is the type of damage being done and affects the Weakness - Resistance of the Target |
|**Resistance Modifer (W-R Mod)**| This is the modifier for the Bonus Damage based on whether the Target is resistant to the Attack Type. This is part of Armor equipped. |
|**Specialty**| During Character Creation, the charater has the stats they specialize in chosen. This can be 1, 2, or all 3 of the stats, but the Willpower distributes to the Specialties only once it reaches a whole distibuted point per Specialty. <br> Ex. if all three are selected and the Willpower is at `14`, though `14 / 3` is `4.6666...`, only `4` points are distributed to each Specialty stat with no *overflow* capability.|
|**SET Points**| SET is short for Special Event Triggers. A SET Point is gained per qualifying Room Generation Roll and is used to help determine which Special Event occurs in conjunction with a dice roll, if this is a Rogue Campaign.|

|Stat | Description | Calculation (if Applicable)|
|--|--|--|
|***Level***| This is a reflection of one's experience as an adventurer. | Reflects rooms cleared |
|***Might***| This is meant to represent Strength-based qualities. | This will be an inital Roll of two dice + Points allocated during level ups |
|***Finesse***| This is meant to represent Speed and Dexterous based qualities. | This will be an inital Roll of two dice + Points allocated during level ups |
|***Wit***| This is meant to represent Intelligence and Wisdom based qualities. | This will be an inital Roll of two dice + Points allocated during level ups |
|***Willpower***| This is meant to represent the actor's Will and Motivation | 3 + Points allocated during level ups |
|**Specialties**| These are the stats chosen to specialize in and distribute the Willpower points into. This creates the Total stats listed below. | - |
|***Total Might***| This is meant represent Strength-based qualities affected by Willpower. | Might + Willpower Distributed by Specialty|
|***Total Finesse***| This is meant represent Speed and Dexterous based qualities affected by Willpower. | Finesse + Willpower Distributed by Specialty |
|***Total Wit***| This is meant represent Intelligence and Wisdom based qualities affected by Willpower. | Wit + Willpower Distributed by Specialty |
|**Resource Pool**| These the pools used to soak damage. They are dictated by individual stats. They are listed as HP, DP, and BP below. |-|
|***Health Points (HP)***| This is the ammount of Hit Points Available to the player in their Resource Pools based on Might| Total Might + Level|
|***Dodge Points (DP)***| This is the ammount of Dodge Points Available to the player in their Resource Pools based on Finesse| Total Finesse + Level |
|***Barrier Points (BP)***| This is the ammount of Barrier Points Available to the player in their Resource Pools based on Wit | Total Wit + Level |


### Attack Calculator
```mermaid

flowchart LR

subgraph AttackCalculations[Attack Calculations]
    SummaryNote["All attacks use a Base Attack with a Skill + Level Modifier with Bonus Damage multiplied by the Weakness/Resistance Modifier
    <br>
    i.e. (Level/10 + Skill/10 + 1) x Base Dice Roll + (Weakness and Resistance Modifer) x Total Skill points for Weapon Type
    <br>
    Ex. 
    Rufus lv. 12
    Might 15
    Finesse 13
    Wit 5
    Willpower: 3
    Weapon Type: Might
    Attack Type: Pierce
    Attack Calculation:
    (1+1+1) x Base Attack Roll + (Weak-Resist Modifer) x 15
    or
    3 x 1D6 + W-R x 15"]

        subgraph NormalAttack["Normal Attack"]
            subgraph baseAttack["Base Attack"]
                BaseDice("All Attacks have a base of One die that is multiplied by a Level Modifier") -->
                LevelDice["Add a Die per 10 levels"]
            end
            subgraph skillBonus["Skill Bonus"]
                LevelDice-->
                WhatWeaponType{What is the Weapon Type?}--"Might"-->MightDice
                WhatWeaponType--"Finesse"-->FinesseDice
                WhatWeaponType--"Magic/Wit"-->IsTomeEquipped

                subgraph MightWeaponAttackCalc[Might Weapon Attack Calculation]
                    MightDice[1 point per 10 Total Might]
                end
                subgraph FinesseWeaponAttackCalc[Finesse Weapon Attack Calculation]
                    FinesseDice[Finesse Weapons do not get a weapon bonus; they get a Counter Attack.]
                end
                subgraph MagicAttackCalc[Magic Attack Calculation]
                    IsTomeEquipped{Is the Magic Tome equipped?}
                    IsTomeEquipped --"Yes"--> WitDice[1 point per 10 levels in Wit]
                    IsTomeEquipped --"No"--> NoWitBonus[No Wit Bonus]
                end
            end
            MightDice-->BonusResModifer
            FinesseDice-->BonusResModifer
            WitDice-->BonusResModifer
            NoWitBonus-->BonusResModifer
            subgraph BonusCalculation["Bonus Calculation"]
                BonusResModifer{"Is Target Resistant to the Attack Type?"}
                BonusResModifer --"No" --> BonuesWeakModifier{"Is the Target Weak to the Attack Type?"}
                BonusResModifer --"Yes" --> NullifyBonus["Modifier is x0; bonus is nullified."]
                BonuesWeakModifier --"No"--> NormalModifer["Modifier is x1"]
                BonuesWeakModifier --"Yes"--> WeakModifer["Modifier is x2"] 
                NullifyBonus --> FinalBonusStat["Bonus is the corresponding Total Stat for the Weapon Type multiplied by the Modifier.<br/> Modifier <b>x</b> Total Stat for Weapon Type"]
                NormalModifer --> FinalBonusStat 
                WeakModifer --> FinalBonusStat 
            end 
            FinalBonusStat --> FinalAttackCalc["Attack is your total dice roll plus the bonus. <br/><br/> E.G. (Level/10 + Stat/10 +1)D6 + Bonus Damage"]
        end
        subgraph CounterAttackCalc[Counterattack Calculations]
            CounterattackDamage["Counterattack is your dice roll with Level and Finesse Modifier. <br/><br/> E.G. (Level/10 + Total Finesse/10) x 1D6"]
            CounterattackDamageExample(Example: <br/> Finesse: 12, Willpower: 9, Finesse is a Specialty. <br/><br/> Attack would be 3 x 1D6)
        end
    end
```

## Leveling Up Flowchart
```mermaid
flowchart LR
 subgraph LevelingSystem["Leveling System"]
        AttributeChoices{"Choose an Attribute"}
        CalcCap[\"Consider the Attribute Cap: <br> Is the selected attribute below 18 or below WillPower (whichever is higher)?"/]
        MightChoice("Might")
        FinesseChoice("Finesse")
        WitChoice("Wit")
        WPChoice("WillPower")
        AddPoint("Add a point to the desired attribute")
        CannotProceed(["This Stat cannot be upgraded yet"])
  end
    LevelUp(("Level Gained")) --> AttributeChoices
    AttributeChoices --> MightChoice & FinesseChoice & WitChoice & WPChoice
    MightChoice --> CalcCap
    FinesseChoice --> CalcCap
    WitChoice --> CalcCap
    CalcCap -- No --> CannotProceed
    CalcCap -- Yes --> AddPoint
    CannotProceed --> AttributeChoices
    WPChoice --> AddPoint
    AddPoint --> LevelUpEnd((Levelling Up complete))
```

## Damage Flowchart
```mermaid
flowchart LR

TakeDamage[Damage is Taken] --> HumOrCreat{Is the character taking damage a Simple or Complex Type?}

subgraph HandlingDamage["Handling Damage"]
    HumOrCreat --"Complex"--> damageWaterfall[/Damage cascades down the Resource Pools but does not spill into the next pool.\]
    damageWaterfall --> BPCheck{Is BP above Zero?}
    BPCheck --"Yes"--> BPDrain[Then BP takes the damage and goes no lower than Zero. ]
    BPCheck --"No"--> DPCheck{Is DP above Zero?}
    DPCheck --"Yes"--> DPDrain[Then DP takes the damage and goes no lower than Zero. ]
    DPCheck --"No"--> HPCheck{Is HP above Zero?}
    HPCheck --"Yes"--> HPDrain[Then HP takes the damage and goes no lower than Zero. Once HP hits Zero, this character is Dead and no longer in play.]
    HPCheck --"No"--> SupposedToBeDead[[This character is supposed to be dead and not being attacked anymore. </br>Attack wasted.]]
    HumOrCreat --"Simple"--> HPCheck
end

BPDrain -->DamageTaken[Damage has been received]
DPDrain -->DamageTaken
HPDrain -->DamageTaken
SupposedToBeDead --> DamageTaken
```
# 🧩 Dungeon Room Layouts

- **Total roll combinations:** 36
- **Unique layouts:** 28
- **Duplicate combinations:** 8 (~22.2%)

Each layout is determined by rolling **1d6 for X** and **1d6 for Y**. Doors appear at the **center row** and **center column** (cross-door rule).

**Legend:** `[x]` = wall, `[o]` = open space


---

## Layout 1
**Produced by rolls:** (x=1, y=1)

```text
[x][o][x]
[o][o][o]
[x][o][x]
```

---

## Layout 2
**Produced by rolls:** (x=1, y=2), (x=1, y=3)

```text
[x][o][x]
[x][o][x]
[o][o][o]
[x][o][x]
[x][o][x]
```

---

## Layout 3
**Produced by rolls:** (x=1, y=4), (x=1, y=5)

```text
[x][o][x]
[x][o][x]
[x][o][x]
[o][o][o]
[x][o][x]
[x][o][x]
[x][o][x]
```

---

## Layout 4
**Produced by rolls:** (x=1, y=6)

```text
[x][o][x]
[x][o][x]
[x][o][x]
[x][o][x]
[o][o][o]
[x][o][x]
[x][o][x]
[x][o][x]
[x][o][x]
```

---

## Layout 5
**Produced by rolls:** (x=2, y=1), (x=3, y=1)

```text
[x][x][o][x][x]
[o][o][o][o][o]
[x][x][o][x][x]
```

---

## Layout 6
**Produced by rolls:** (x=2, y=2), (x=2, y=3), (x=3, y=2)

```text
[x][x][o][x][x]
[x][x][o][x][x]
[o][o][o][o][o]
[x][x][o][x][x]
[x][x][o][x][x]
```

---

## Layout 7
**Produced by rolls:** (x=2, y=4), (x=2, y=5)

```text
[x][x][o][x][x]
[x][x][o][x][x]
[x][x][o][x][x]
[o][o][o][o][o]
[x][x][o][x][x]
[x][x][o][x][x]
[x][x][o][x][x]
```

---

## Layout 8
**Produced by rolls:** (x=2, y=6)

```text
[x][x][o][x][x]
[x][x][o][x][x]
[x][x][o][x][x]
[x][x][o][x][x]
[o][o][o][o][o]
[x][x][o][x][x]
[x][x][o][x][x]
[x][x][o][x][x]
[x][x][o][x][x]
```

---

## Layout 9
**Produced by rolls:** (x=3, y=3)

```text
[x][x][o][x][x]
[x][o][o][o][x]
[o][o][o][o][o]
[x][o][o][o][x]
[x][x][o][x][x]
```

---

## Layout 10
**Produced by rolls:** (x=3, y=4)

```text
[x][x][o][x][x]
[x][x][o][x][x]
[x][o][o][o][x]
[o][o][o][o][o]
[x][o][o][o][x]
[x][x][o][x][x]
[x][x][o][x][x]
```

---

## Layout 11
**Produced by rolls:** (x=3, y=5)

```text
[x][x][o][x][x]
[x][o][o][o][x]
[x][o][o][o][x]
[o][o][o][o][o]
[x][o][o][o][x]
[x][o][o][o][x]
[x][x][o][x][x]
```

---

## Layout 12
**Produced by rolls:** (x=3, y=6)

```text
[x][x][o][x][x]
[x][x][o][x][x]
[x][o][o][o][x]
[x][o][o][o][x]
[o][o][o][o][o]
[x][o][o][o][x]
[x][o][o][o][x]
[x][x][o][x][x]
[x][x][o][x][x]
```

---

## Layout 13
**Produced by rolls:** (x=4, y=1), (x=5, y=1)

```text
[x][x][x][o][x][x][x]
[o][o][o][o][o][o][o]
[x][x][x][o][x][x][x]
```

---

## Layout 14
**Produced by rolls:** (x=4, y=2), (x=5, y=2)

```text
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
[o][o][o][o][o][o][o]
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
```

---

## Layout 15
**Produced by rolls:** (x=4, y=3)

```text
[x][x][x][o][x][x][x]
[x][x][o][o][o][x][x]
[o][o][o][o][o][o][o]
[x][x][o][o][o][x][x]
[x][x][x][o][x][x][x]
```

---

## Layout 16
**Produced by rolls:** (x=4, y=4)

```text
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
[x][x][o][o][o][x][x]
[o][o][o][o][o][o][o]
[x][x][o][o][o][x][x]
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
```

---

## Layout 17
**Produced by rolls:** (x=4, y=5)

```text
[x][x][x][o][x][x][x]
[x][x][o][o][o][x][x]
[x][x][o][o][o][x][x]
[o][o][o][o][o][o][o]
[x][x][o][o][o][x][x]
[x][x][o][o][o][x][x]
[x][x][x][o][x][x][x]
```

---

## Layout 18
**Produced by rolls:** (x=4, y=6)

```text
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
[x][x][o][o][o][x][x]
[x][x][o][o][o][x][x]
[o][o][o][o][o][o][o]
[x][x][o][o][o][x][x]
[x][x][o][o][o][x][x]
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
```

---

## Layout 19
**Produced by rolls:** (x=5, y=3)

```text
[x][x][x][o][x][x][x]
[x][o][o][o][o][o][x]
[o][o][o][o][o][o][o]
[x][o][o][o][o][o][x]
[x][x][x][o][x][x][x]
```

---

## Layout 20
**Produced by rolls:** (x=5, y=4)

```text
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
[x][o][o][o][o][o][x]
[o][o][o][o][o][o][o]
[x][o][o][o][o][o][x]
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
```

---

## Layout 21
**Produced by rolls:** (x=5, y=5)

```text
[x][x][x][o][x][x][x]
[x][o][o][o][o][o][x]
[x][o][o][o][o][o][x]
[o][o][o][o][o][o][o]
[x][o][o][o][o][o][x]
[x][o][o][o][o][o][x]
[x][x][x][o][x][x][x]
```

---

## Layout 22
**Produced by rolls:** (x=5, y=6)

```text
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
[x][o][o][o][o][o][x]
[x][o][o][o][o][o][x]
[o][o][o][o][o][o][o]
[x][o][o][o][o][o][x]
[x][o][o][o][o][o][x]
[x][x][x][o][x][x][x]
[x][x][x][o][x][x][x]
```

---

## Layout 23
**Produced by rolls:** (x=6, y=1)

```text
[x][x][x][x][o][x][x][x][x]
[o][o][o][o][o][o][o][o][o]
[x][x][x][x][o][x][x][x][x]
```

---

## Layout 24
**Produced by rolls:** (x=6, y=2)

```text
[x][x][x][x][o][x][x][x][x]
[x][x][x][x][o][x][x][x][x]
[o][o][o][o][o][o][o][o][o]
[x][x][x][x][o][x][x][x][x]
[x][x][x][x][o][x][x][x][x]
```

---

## Layout 25
**Produced by rolls:** (x=6, y=3)

```text
[x][x][x][x][o][x][x][x][x]
[x][x][o][o][o][o][o][x][x]
[o][o][o][o][o][o][o][o][o]
[x][x][o][o][o][o][o][x][x]
[x][x][x][x][o][x][x][x][x]
```

---

## Layout 26
**Produced by rolls:** (x=6, y=4)

```text
[x][x][x][x][o][x][x][x][x]
[x][x][x][x][o][x][x][x][x]
[x][x][o][o][o][o][o][x][x]
[o][o][o][o][o][o][o][o][o]
[x][x][o][o][o][o][o][x][x]
[x][x][x][x][o][x][x][x][x]
[x][x][x][x][o][x][x][x][x]
```

---

## Layout 27
**Produced by rolls:** (x=6, y=5)

```text
[x][x][x][x][o][x][x][x][x]
[x][x][o][o][o][o][o][x][x]
[x][x][o][o][o][o][o][x][x]
[o][o][o][o][o][o][o][o][o]
[x][x][o][o][o][o][o][x][x]
[x][x][o][o][o][o][o][x][x]
[x][x][x][x][o][x][x][x][x]
```

---

## Layout 28
**Produced by rolls:** (x=6, y=6)

```text
[x][x][x][x][o][x][x][x][x]
[x][x][x][x][o][x][x][x][x]
[x][x][o][o][o][o][o][x][x]
[x][x][o][o][o][o][o][x][x]
[o][o][o][o][o][o][o][o][o]
[x][x][o][o][o][o][o][x][x]
[x][x][o][o][o][o][o][x][x]
[x][x][x][x][o][x][x][x][x]
[x][x][x][x][o][x][x][x][x]
```
