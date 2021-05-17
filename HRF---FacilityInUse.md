Buildings may also have resource adjustments linked to their use, allowing buildings to also require a hediff to use them.

	<comps>
		<li Class="HediffResourceFramework.CompProperties_FacilityInUse_StatBoosters">
			<statBoosters>
				<li>
					<hediff>FE_FusionReactor</hediff>
					<applyToPart>torso</applyToPart>
					<resourcePerSecond>-5</resourcePerSecond>
					<addHediffIfMissing>false</addHediffIfMissing>
					<!-- in case if you want to make resourcePerSecond to add resource amount. works only for positive resourcePerSecond fields -->
					<qualityScalesResourcePerSecond>true</qualityScalesResourcePerSecond>
					<!-- this will affect only resource consumption (ie masterwork furniture will drain the resource more) -->
					<statOffsets>
						<BedRestEffectiveness>0.5</BedRestEffectiveness>
						<WorkTableWorkSpeedFactor>0.5</WorkTableWorkSpeedFactor>
						<WorkTableEfficiencyFactor>0.5</WorkTableEfficiencyFactor>
					</statOffsets>
					<statFactors>
						<BedRestEffectiveness>2</BedRestEffectiveness>
						<WorkTableWorkSpeedFactor>0.5</WorkTableWorkSpeedFactor>
						<WorkTableEfficiencyFactor>0.5</WorkTableEfficiencyFactor>
					</statFactors>
					
					<glowOnlyPowered>true</glowOnlyPowered>
					<glowerOptions>
						<glowRadius>10</glowRadius>
						<glowColor>(52,87,13,0)</glowColor>
						<overlightRadius>0</overlightRadius>
					</glowerOptions>
					
					<preventUseIfHediffMissing>true</preventUseIfHediffMissing>
					<cannotUseMessageKey>FE.CannotUseMissingFusionReactor</cannotUseMessageKey>
					<toggleResourceUse>true</toggleResourceUse>
					<toggleResourceGizmoTexPath>UI/Designators/Cancel</toggleResourceGizmoTexPath>
					<toggleResourceLabel>Toggle fusion reactor use</toggleResourceLabel>
					<toggleResourceDesc>Toggle fusion reactor use</toggleResourceDesc>
					<increaseQuality>6</increaseQuality>
					<increaseQualityCeiling>Legendary</increaseQualityCeiling>
					
					<outputStatOffsets>
						<Beauty>5</Beauty>
					</outputStatOffsets>
					<outputStatFactors>
						<Beauty>2</Beauty>
					</outputStatFactors>
				</li>
			</statBoosters>
		</li>
	</comps>

* hediff - determines which hediff resource is affected.
* applyToPart - Accepts body part defs, allows specific application of the resource to a body part. Defaults to whole body.
* resourcePerSecond - determines how much the resource is affected per second. Accepts positive and negative integers.
* addHediffIfMissing - boolean which allows the object being used to add a hediff to the user.
* qualityScalesResourcePerSecond - boolean which determines if the quantity in resourcePerSecond scales with quality for applicable furniture
* statOffsets - accepts any stat offset field, and allows the value to be added/subtracted from the building while the resource is being used OR if the hediff is present.
* statFactors - accepts any stat factor field, and allows the value to be applied to the building while the resource is being used OR if the hediff is present.
* glowerOptions - Modifies glow properties of the thing when it is powered (or otherwise)
* glowOnlyPowered - Requires the building to be powered in order for the glow to render.
* glowRadius - Integer amount showing how large the glow radius is.
* glowColor - RGB for the color of the glow.
* overlightRadius - Integer amount for sunlight-quality light radius from the object.
* preventUseIfHediffMissing - boolean that allows a building to be restricted from use unless the using pawn has the defined hediff.
* cannotUseMessageKey - language key value that displays when the building cannot be used.
* toggleResourceUse - boolean which determines if the resource use for a building can be toggled.
* toggleResourceGizmoTexPath - texture path that determines what image displays on the gizmo.
* toggleResourceLabel - string value that determines what the gizmo is labeled as.
* toggleResourceDesc - string value that displays the description on the gizmo.
* increaseQuality - numeric value that increases the quality of produced items by this amount. Decimals will function like % chance, 1.5 would be a 50% chance to get 1 quality increase and 50% chance to get 2 quality increase.
* increaseQualityCeiling - Accepts quality labels (Awful, Poor, Normal, Good, Excellent, Masterwork, Legendary) and will prevent the quality increase from going over this ceiling value.
* outputStatOffsets - Accepts statdefs. Format is `<statDefName>value</statDefName>`. Will only affect statdefs present on the item, does not add new statdefs to an item. This affects the statdef offset (flat) value of items created on an associated workbench with these values.
* outputStatFactors - Accepts statdefs. Format is `<statDefName>value</statDefName>`. Will only affect statdefs present on the item, does not add new statdefs to an item. This affects the statdef factor (multiplicative) value of items created on an associated workbench with these values.
