CompMaintainableResourceBuilding allows a building to have a maintenance comp similar to that of an insect hive, only with pawns being able to interact with it. Can work without resources, but works best with resources. When CompProperties_FacilityInUse_StatBoosters is present on the object, it will adhere to the values in resourcePerSecond and/or resourceOnComplete while maintaining and can be restricted only to pawns who possess the resource.


	<comps>
		<li Class="CompProperties_Maintainable">
			<compClass>HediffResourceFramework.CompMaintainableResourceBuilding</compClass>
			<ticksHealthy>600</ticksHealthy>
			<ticksNeedsMaintenance>0</ticksNeedsMaintenance>
			<damagePerTickRare>10</damagePerTickRare>
		</li>
	</comps>

* compClass - Required to match this string, uses the built-in jobgiver/workgiver provided in the framework.
* ticksHealthy - How many ticks the building will remain "healthy" and not incur damage from lacking maintenance.
* ticksNeedsMaintenance - How many ticks the building will warn colonists. No damage is taken until this value reaches 0 (hidden value), at which point damage will be applied per rare tick.
* damagePerTickRare - How much damage is pushed to the building when it requires maintenance.

