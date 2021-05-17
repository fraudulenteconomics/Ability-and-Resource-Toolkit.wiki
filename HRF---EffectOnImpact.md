DamageDefs may also be used to apply hediffs and hediffResources.

	<modExtensions>
		<li Class="HediffResourceFramework.EffectOnImpact">
			<resourceEffects>
				<li>
					<hediffDef>FE_AbsorptionBarrier</hediffDef>
					<adjustTargetResource>-10</adjustTargetResource>
					<delayTargetOnDamage>2400</delayTargetOnDamage>
					<addHediffIfMissing>false</addHediffIfMissing>
					<applyToPart>torso</applyToPart>
					<applyToDamagedPart>True</applyToDamagedPart>
				</li>
			</resourceEffects>
		</li>
	</modExtensions>

This mod extension is applied to damagedefs, and it allows damage types to affect resources.

* hediffDef - defines the resource to be adjusted.
* adjustTargetResource - integer value that adjusts the resource amount, accepts positive and negative values. Will not overwrite resources that can be 0 value.
* delayTargetOnDamage - float range that determines how much delay is added to the resource when this effect is applied. Range is defined with 100~1000.
* addHediffIfMissing - boolean value that determines if the resource can be applied.
* applyToPart - Accepts body part defs, allows specific application of the resource to a body part. Defaults to whole body.
* applyToDamagedPart - Boolean value that determines if the damage applies the hediffdef to the damaged body part, specified part, or if none specified, whole body.
