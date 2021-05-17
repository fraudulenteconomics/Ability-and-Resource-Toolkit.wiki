BuildingSpawnOptions allows a built or placed item to be replaced with either a new thingdef or have it's stuffdef changed. Works best with a "blank" or generic item that can be changed into something else. Avoid chaining together objects when possible to avoid performance loops. The above, if placed into a bed def, would replace the thing with a golden double bed if built on soil, or a plasteel single bed if built on gravel.


	<modExtensions>
		<li Class="HediffResourceFramework.BuildingSpawnOptions">
			<materialReplaces>
				<li>
					<floorDef>Soil</floorDef>
					<replaceWithThingDef>DoubleBed</replaceWithThingDef>
					<replaceWithStuffDef>Gold</replaceWithStuffDef>
				</li>
				<li>
					<floorDef>Gravel</floorDef>
					<replaceWithThingDef>Bed</replaceWithThingDef>
					<replaceWithStuffDef>Plasteel</replaceWithStuffDef>
				</li>
			</materialReplaces>
		</li>
	</modExtensions>

* floorDef - Accepts floor thingdefs. The floor the object is being built upon that will be checked against.
* replaceWithThingDef - Accepts thingdefs (safest to use the same size objects, 2x2 into another 2x2 object). Replaces the built thing with the specified thingdef.
* replaceWithStuffDef - Accepts stuffdefs. If no replaceWithThingDef is specified, replaces the built thing with the defined stuffdef. If it is defined, changes the stuff on the replaced thingdef to this value.
