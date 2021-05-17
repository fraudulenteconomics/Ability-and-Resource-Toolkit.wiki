Ingestibles (drugs, food, etc) may also be used to provide and manipulate resources.

	<ingestible>
		<outcomeDoers>
			<li Class="HediffResourceFramework.IngestionOutcomeDoer_GiveHediffResource">
				<hediffDef>FE_ShieldInjector</hediffDef>
				<applyToPart>torso</applyToPart>
				<resourcePercent>1</resourcePercent>
				<resourceAdjust>100</resourceAdjust>
				<addHediffIfMissing>true</addHediffIfMissing>
				<blacklistHediffsPreventAdd>
				</blacklistHediffsPreventAdd>
				<blacklistHediffPoison>
				</blacklistHediffPoison>
				<blacklistHediffPoisonMessage>insert here</blacklistHediffPoisonMessage>
				<cannotDrinkReason>insert here</cannotDrinkReason>
			</li>
		</outcomeDoers>
	</ingestible>

This outcomedoer class allows resources to be added and adjusted.

* hediffDef - Defines the hediff to be adjusted.
* applyToPart - Accepts body part defs, allows specific application of the resource to a body part. Defaults to whole body.
* resourcePercent -  integer value that determines what percent of the maxCapacity is adjusted when the item is ingested.
* resourceAdjust - integer value that determines what flat value is adjusted, accepts positive and negative values.
* addHediffIfMissing - boolean value that determines if the resource is added.
* blacklistHediffsPreventAdd list value of hediff defs that will trigger the poison effect when the item is ingested.
* blacklistHediffPoison - hediffdef that is added when poison effect triggered.
* cannotDrinkReason - string that will show on menu as warning when conflicting hediff present.
