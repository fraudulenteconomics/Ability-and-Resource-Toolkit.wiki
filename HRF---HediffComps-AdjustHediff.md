Hediff defs may also be used to adjust hediff resource amounts and maximums.

	<comps>
		<li Class="HediffResourceFramework.HediffCompProperties_AdjustHediffs">
			<resourceSettings>
				<li>
					<hediff>FE_FusionReactor</hediff>
					<resourcePerSecond>1</resourcePerSecond>
					<addHediffIfMissing>true</addHediffIfMissing>
					<maxResourceCapacityOffset>50</maxResourceCapacityOffset>
				</li>
			</resourceSettings>
		</li>
	</comps>

These values, added to a hediff comps, allow resource adjustment (also allows other hediffs to affect different resources).

* hediff - defines he hediff resource to be affected.
* resourcePerSecond - integer value that determines how much the resource is adjusted, accepts positive and negative values up to 0.00.
* addHediffIfMissing - boolean value that determines if the resource is added if it is missing.
* maxResourceCapacityOffset - integer value that determines how much the resource capacity is adjusted, accepts positive and negative values.
* postUseDelayMultiplier - integer value that multiplies the postUseDelay of any verbs using this hediff resource. 0.6 would reduce by 40%, multiple values art multiplicative, 0.9 and 0.75 would be 0.675, not 0.65. Higher values will increase this delay, but will not add it where it does not already exist.
* postDamageDelayMultiplier integer value that multiplies the postDamageDelay of any hediff resources possessing it. 0.6 would reduce by 40%, multiple values art multiplicative, 0.9 and 0.75 would be 0.675, not 0.65. Higher values will increase this delay, but will not add it where it does not already exist.
