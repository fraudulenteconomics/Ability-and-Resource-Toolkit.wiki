ResourceSettingsPerStages allows different resource adjustments to happen at varying stages of another hediff. Each li value corresponds with the respective stage, so the first 3 li skip the first 3 stages, then the next one can contain another li for each hediff to adjust.


	<stages>                 
		<li Class="HediffResourceFramework.HediffCompProperties_AdjustHediffsPerStages">
			<resourceSettingsPerStages>
				<li/>
				<li/>
				<li/>
				<li>
					<li>
						<hediff>FE_FusionReactor</hediff>
						<resourcePerSecond>1</resourcePerSecond>
						<addHediffIfMissing>true</addHediffIfMissing>
						<maxResourceCapacityOffset>50</maxResourceCapacityOffset>
						<postUseDelayMultiplier>0.6</postUseDelayMultiplier>
						<postDamageDelayMultiplier>0.6</postDamageDelayMultiplier>
						<applyToPart>torso</applyToPart>
					</li>
				</li>
			</resourceSettingsPerStages>
		</li>
	</stages>

(This is difficult to read, so what this means is that the Fusion Reactor Hediff has 4 stages, and the values shown affect the 4th stage (in order))

* hediff - hediff to be adjusted.
* resourcePerSecond - integer that adjusts the resource by the value each second, accepts positive and negative values.
* addHediffIfMissing - boolean value that determines if a hediff is added by the adjustment.
* maxResourceCapacityOffset - integer value that determines the adjustment of the resource max capacity, accepts positive and negative values.
* postUseDelayMultiplier - integer value that multiplies the postUseDelay of any verbs using this hediff resource. 0.6 would reduce by 40%, multiple values art multiplicative, 0.9 and 0.75 would be 0.675, not 0.65. Higher values will increase this delay, but will not add it where it does not already exist.
* postDamageDelayMultiplier integer value that multiplies the postDamageDelay of any hediff resources possessing it. 0.6 would reduce by 40%, multiple values art multiplicative, 0.9 and 0.75 would be 0.675, not 0.65. Higher values will increase this delay, but will not add it where it does not already exist.
* applyToPart - Accepts body part defs, allows specific application of the resource to a body part. Defaults to whole body.
