StatDefs may also be added on a per resource basis. They must be defined in order to show up on things.

		<StatCategoryDef>
			<defName>FE_ResourceLabel</defName>
			<label>Resource</label>
			<displayOrder>0</displayOrder>
			<displayAllByDefault>true</displayAllByDefault>
		</StatCategoryDef>

		<StatDef>
			<defName>FE_FusionReactorPerSecond</defName>
			<workerClass>HediffResourceFramework.StatWorker_ResourceOffset</workerClass> 
			<label>energy per second</label>
			<description>Amount of energy generated per second.</description>
			<category>FE_ResourceLabel</category>
			<displayPriorityInCategory>10</displayPriorityInCategory>
			<toStringStyle>FloatTwo</toStringStyle>
			<defaultBaseValue>0</defaultBaseValue>
			<modExtensions>
				<li Class="HediffResourceFramework.StatWorkerExtender">
					<hediffResource>FE_FusionReactor</hediffResource>
				</li>
			</modExtensions>
		</StatDef>
			
		<StatDef>
			<defName>FE_FusionReactorCapacity</defName>
			<workerClass>HediffResourceFramework.StatWorker_MaxResourceCapacityOffset</workerClass>
			<label>energy capacity</label>
			<description>Maximum amount of energy.</description>
			<category>FE_ResourceLabel</category>
			<displayPriorityInCategory>9</displayPriorityInCategory>
			<toStringStyle>FloatTwo</toStringStyle>
			<defaultBaseValue>0</defaultBaseValue>
			<modExtensions>
				<li Class="HediffResourceFramework.StatWorkerExtender">
					<hediffResource>FE_FusionReactor</hediffResource>
				</li>
			</modExtensions>
		</StatDef>

* `<workerClass>HediffResourceFramework.StatWorker_ResourceOffset</workerClass>` - Allows the resource per second offset to be tracked in a stat sheet.
* `<workerClass>HediffResourceFramework.StatWorker_MaxResourceCapacityOffset</workerClass>` - Allows the max resource capacity offset to be tracked in a stat sheet.
