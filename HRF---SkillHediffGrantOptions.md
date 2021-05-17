SkillHediffGrantOptions (added via patch to skillDef) allows hediffs to be granted when specific skill thresholds are met and/or when passions are present. While not overtly necessary, this can be used to add some flavor if needed.

	<li Class="PatchOperationAddModExtension">
		<xpath>/Defs/SkillDef[defName="Shooting"]</xpath>
		<value>
			<li Class="HediffResourceFramework.SkillHediffGrantOptions">
				<hediffGrantRequirements>
					<li>
						<minLevel>5</minLevel>
						<minPassion>None</minPassion>
						<hediff>Carcinoma</hediff>
						<requiredSkills>
							<li>
								<skill>Melee</skill>
								<minLevel>1</minLevel>
								<minPassion>None</minPassion>
							</li>
							<li>
								<skill>Construction</skill>
								<minLevel>1</minLevel>
								<minPassion>None</minPassion>
							</li>
						</requiredSkills>
					</li>
				</hediffGrantRequirements>
			</li>
		</value>
	</li>


* hediffGrantRequirements - main wrapper list for this feature.
* minLevel - accepts numeric values (0-20) to designate the lowest skill level this will look for.
* minPassion - accepts None, Minor, Major values. Determines what minimum passion level this will look for. Defaults to none.
* hediff - defines the hediffdef or HediffResourceDef that is acquired when the requirements are met.
* requiredSkills - secondary wrapper for secondary skill requirements.
* skill - accepts skilldefs, defines the skilldef to check for.
* minLevel and minPassion are the same as above.