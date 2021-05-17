AdjustHediffsArea allows a thing (largely anything, including animals) to push a hediff onto nearby pawns.

	<comps>
		<li Class="HediffResourceFramework.CompProperties_AdjustHediffsArea">
			<stackEffects>true</stackEffects>
			<stackMax>2</stackMax>
			<resourceSettings>
				<li>
					<hediff>FE_AbsorptionBarrier</hediff>
					<resourcePerSecond>1</resourcePerSecond>
					<qualityScalesResourcePerSecond>false</qualityScalesResourcePerSecond>
					<addHediffIfMissing>false</addHediffIfMissing>
					<removeOutsideArea>false</removeOutsideArea>
					<addToCaster>false</addToCaster>
					<maxResourceCapacityOffset>50</maxResourceCapacityOffset>
					<qualityScalesCapacityOffset>false</qualityScalesCapacityOffset>
					<radius>6.9</radius> 
					<worksThroughWalls>false</worksThroughWalls>
					<affectsAllies>true</affectsAllies>
					<affectsEnemies>false</affectsEnemies>
					<postUseDelayMultiplier>0.6</postUseDelayMultiplier>
					<postDamageDelayMultiplier>0.6</postDamageDelayMultiplier>
				</li>
			</resourceSettings>
		</li>
	</comps>

	<placeWorkers>
		<li>HediffResourceFramework.PlaceWorker_ShowHediffAreaRadius</li>
	</placeWorkers>

Comp available for all thingdefs with comps that applies the defined hediff resource in a defined area. If applied to apparel or weapons, will only cast the effect while on the ground.

* stackEffects - boolean value that determines if multiple sources of this effect can stack on the same pawns.
* stackMax - determines how many sources can stack together on the same pawns.
* hediff - defines the hediff resource to be affected.
* resourcePerSecond - integer value that defines how much resource to be adjusted per second, accepts positive and negative values.
* addHediffIfMissing - boolean value that determines if the resource is added if the pawn does not possess it.
* qualityScalesResourcePerSecond - boolean value that allows resourcePerSecond to scale with item quality.
* removeOutsideArea - boolean value that determines if the resource should be removed when the pawn leaves the area, will not overwrite other methods that add resources permanently.
* addToCaster - Boolean value that determines if the pawn casting the effect also receives the effect.
* maxResourceCapacityOffset - integer values that defines how much the maximum resource amount is adjusted, accepts positive and negative values.
* qualityScalesCapacityOffset - boolean value that allows maxResourceCapacityOffset to scale with item quality.
* radius - integer value that determines how many tiles outward the effect extends. Links with the placeWorkers definition.
* worksThroughWalls - boolean value that determines if the area follows line of sight rules or not.
* affectsAllies - boolean value that determines if the effects affect colonists.
* affectsEnemies - boolean value that determines if the effects affect hostiles.
* postUseDelayMultiplier - integer value that multiplies the postUseDelay of any verbs using this hediff resource. 0.6 would reduce by 40%, multiple values art multiplicative, 0.9 and 0.75 would be 0.675, not 0.65. Higher values will increase this delay, but will not add it where it does not already exist.
* postDamageDelayMultiplier - integer value that multiplies the postDamageDelay of any hediff resources possessing it. 0.6 would reduce by 40%, multiple values art multiplicative, 0.9 and 0.75 would be 0.675, not 0.65. Higher values will increase this delay, but will not add it where it does not already exist.

The placeworker allows the radius to display when placing a blueprint, and when the resulting object containing the comp is selected/powered.