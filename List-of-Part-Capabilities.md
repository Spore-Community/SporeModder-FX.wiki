List of all available part capabilities, classified by the creation type and usage. Capabilities are used to define both ability stats and part behaviors, so it is recommended to reference existing Spore parts to ensure your part is working correctly.

Most* of the items in this list are `int32` properties; the value is the level of the ability. Add them in your part rigblock files like this:
```
int32 modelCapabilityVocalize 3
```
\*_Note:_ Captain abilities that are upgradeable with the power handle must be used as `vector3` properties, where the 2nd and 3rd values are the minimum and maximum values respectively, like so:
```
vector3 modelCapabilityAdventurerEnergyBlade (2, 1, 3)
```
The purpose of the initial value is unknown. To give a part one of these abilities at a flat, non-upgradeable stat level, all of the 3 values should be set to the desired level. Capabilities below marked with (v3) must use this format.

## Creatures

### Abilities

* 🟥`modelCapabilityCarnivorous`
* 🟩`modelCapabilityHerbivorous`

* 🟦`modelCapabilityCall`
* 🟦`modelCapabilityJump`
* 🟦`modelCapabilityGrasper` (graspers + hand part behavior)
* 🟦`modelCapabilityGlide`
* 🟦`modelCapabilityStealth` (sneak)
* 🟦`modelCapabilitySprint`
* 🟦`modelCapabilitySense` (sight)

* 🟥`modelCapabilityBite`
* 🟥`modelCapabilityCharge`
* 🟥`modelCapabilityStrike`
* 🟥`modelCapabilitySpit`

* 🟩`modelCapabilityVocalize` (sing)
* 🟩`modelCapabilityDance`
* 🟩`modelCapabilityPosture` (pose)
* 🟩`modelCapabilityFlaunt` (charm)

* 🟨`modelCapabilityCreatureSpeed` (speed)
* 🟨`modelCapabilityHealth`

### Part Behaviors

* `modelCapabilityCuteness` (affects editor music, spawn chance)
* `modelCapabilityMean` (affects editor music, spawn chance)

* `modelCapabilitySpine`
* `modelCapabilityMouth`
* `modelCapabilityEye` (sight + part behavior)
* `modelCapabilityEar`
* `modelCapabilityGrasper`
* `modelCapabilityFoot`
* `modelCapabilityLimb`
* `modelCapabilityFin`
* `modelCapabilityWing`

* `modelCapabilityPoke` (horns)
* `modelCapabilityLiquid` (spit row 1)
* `modelCapabilitySolid` (spit row 2)
* `modelCapabilityBash` (club parts)
* `modelCapabilitySlash` (striker parts)

* `modelCapabilitySocial` (affects spawn chance?)
* `modelCapabilityNightVision` (unused)
* `modelCapabilityDayVision` (unused)
* `modelCapabilityNoStretch` (used for model limbs to prevent stretching with IK)

## Cells

* `modelCapabilityCellMouth`
* 🟩`modelCapabilityCellFilter`
* 🟥`modelCapabilityCellJaw`
* 🟦`modelCapabilityCellPoker`

* `modelCapabilityCellEye`
* `modelCapabilityCellMovement`
* 🟦`modelCapabilityCellGameSpeed`

* 🟦`modelCapabilityCellFlagella`
* 🟦`modelCapabilityCellCilia`
* 🟦`modelCapabilityCellJet`

* `modelCapabilityCellWeapon`
* 🟥`modelCapabilityCellSpike`
* 🟥`modelCapabilityCellPoison`
* 🟥`modelCapabilityCellElectric`
* 🟥`modelCapabilityCellWeaponCharging` (electric, creature part versions only)


## Captains

* 🟥`modelCapabilityAdventurerEnergyBlade` (v3)
* 🟥`modelCapabilityAdventurerPulseGun` (v3)
* 🟥`modelCapabilityAdventurerLightningSword` (v3)
* 🟥`modelCapabilityAdventurerMissile` (v3)
* 🟥`modelCapabilityAdventurerPoisonBlade`
* 🟥`modelCapabilityAdventurerSummonSwarm`
* 🟥`modelCapabilityAdventurerFreeze`
* 🟥`modelCapabilityAdventurerMindMeld`
* 🟨`modelCapabilityEnergyRegen`
* 🟨`modelCapabilityAdventurerEnergyStorage`
* 🟨`modelCapabilityAdventurerHealthRegen`
* 🟨`modelCapabilityAdventurerHealthBonus`
* 🟩`modelCapabilityAdventurerHarmoniousSong`
* 🟩`modelCapabilityAdventurerGracefulWaltz`
* 🟩`modelCapabilityAdventurerRoyalCharm`
* 🟩`modelCapabilityAdventurerRadiantPose`
* 🟩`modelCapabilityAdventurerInspiringSong` (v3)
* 🟩`modelCapabilityAdventurerStunningDance` (v3)
* 🟩`modelCapabilityAdventurerHoloCharm` (v3)
* 🟩`modelCapabilityAdventurerConfettiPose` (v3)
* 🟦`modelCapabilityAdventurerSprintBurst`
* 🟦`modelCapabilityAdventurerHover`
* 🟦`modelCapabilityAdventurerStealthField`
* 🟦`modelCapabilityAdventurerJumpJet`
* 🟨`modelCapabilityAdventurerBattleArmor`
* 🟨`modelCapabilityAdventurerShieldGenerator`
* 🟨`modelCapabilityAdventurerPoweredArmor`
* 🟨`modelCapabilityAdventurerAbsorptionShield`

## Tribal Accessories

* 🟨`modelCapabilityTribeArmor`
* 🟥`modelCapabilityTribeAttack`
* 🟦`modelCapabilityTribeFishing` (unused)
* 🟦`modelCapabilityTribeGather`
* 🟩`modelCapabilityTribeSocial`

## Vehicles

* 🟩`modelCapabilityDefense`
* 🟦`modelCapabilitySpeed`
* 🟩`modelCapabilityReligiousPower`
* 🟥`modelCapabilityMilitaryPower`
* 🟦`modelCapabilityEconomicPower`

## Flora

* `modelCapabilityPerch` (unused)
* `modelCapabilityFruit` (grows fruit from this part)