WeaponAdjustHediffs and ApparelAdjustHediffs both work the same way, but are specified for their respective things. This is used to restrict use of equipment to pawns only possessing a specific resource, modifiers to the resource per second or maximum resource available, and other various features.

    <comps>
			<li Class="HediffResourceFramework.CompProperties_ApparelAdjustHediffs"> OR <li Class="HediffResourceFramework.CompProperties_WeaponAdjustHediffs"> 
				<resourceSettings>
					<li>
						<hediff>FE_FusionReactor</hediff>
						<applyToPart>torso</applyToPart>
						<resourcePerSecond>1</resourcePerSecond>
						<qualityScalesResourcePerSecond>false</qualityScalesResourcePerSecond>
						<addHediffIfMissing>false</addHediffIfMissing>
						<maxResourceCapacityOffset>-30</maxResourceCapacityOffset>
						<qualityScalesCapacityOffset>false</qualityScalesCapacityOffset>
						<cannotEquipReason>No available fusion connection.</cannotEquipReason>
						<disallowEquipIfHediffMissing>true</disallowEquipIfHediffMissing>
						<dropIfHediffMissing>true</dropIfHediffMissing>
						<overCapacityReasonKey>HRF.FusionReactorOverCapacityReason</overCapacityReasonKey>
						<dropIfOverCapacity>true</dropIfOverCapacity>
						<blackListHediffsPreventEquipping>
						</blackListHediffsPreventEquipping>
						<dropWeaponOrApparelIfBlacklistHediff>
						</dropWeaponOrApparelIfBlacklistHediff>
						<postUseDelayMultiplier>0.6</postUseDelayMultiplier>
						<postDamageDelayMultiplier>0.6</postDamageDelayMultiplier>
					</li>
				 </resourceSettings>
			</li>

    </comps>

Added to comps for apparel and weapons, these settings handle the main resource application settings for equipment.

* hediff - defines the hediff resource to apply the values to.
* applyToPart - Accepts body part defs, allows specific application of the resource to a body part. Defaults to whole body.
* addHediffIfMissing - boolean value that determines if the item should apply the resource hediff if absent when the item is on the pawn.
* resourcePerSecond defines the amount of resource to be adjusted per second, accepts positive and negative values, accepts decimals up to 0.00.
* qualityScalesResourcePerSecond - boolean value that allows resourcePerSecond to scale with item quality.
* maxResourceCapacityOffset defines the max amount of resource a hediff can have, accepts positive and negative integers.
* qualityScalesCapacityOffset boolean value that allows maxResourceCapacityOffset to scale with item quality.
* cannotEquipReason - String that allows a custom message on menus that shows why an item cannot be equipped.
* disallowEquipIfHediffMissing - boolean value that determines if gear can be equipped without the associated hediff being present on the pawn.
* dropIfOverCapacity - boolean value that determines if the item can remain equipped if maxCapacity drops below 0. Will drop the highest offset item until resource is over 0.
* overCapacityReasonKey key value that allows a custom alert message when an item triggers over capacity.
* blackListHediffsPreventEquipping list value of hediff defnames that can be used to prevent the item from being equipped.
* cannotEquipReasonIncompatible - string that allows a custom message on menus that shows why an item has a resource conflict.
* dropWeaponOrApparelIfBlacklistHediff - list value of hediff defnames that detemines if items should be dropped when conflicting hediffs are present.
* postUseDelayMultiplier - integer value that multiplies the postUseDelay of any verbs using this hediff resource. 0.6 would reduce by 40%, multiple values are multiplicative, 0.9 and 0.75 would be 0.675, not 0.65. Higher values will increase this delay, but will not add it where it does not already exist.
* postDamageDelayMultiplier integer value that multiplies the postDamageDelay of any hediff resources possessing it. 0.6 would reduce by 40%, multiple values are multiplicative, 0.9 and 0.75 would be 0.675, not 0.65. Higher values will increase this delay, but will not add it where it does not already exist.
