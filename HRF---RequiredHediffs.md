requiredHediffs allows "set bonuses" to be applied when designated hediffs (and severity if defined) are present on the pawn, it will automatically add the hediff these fields are present on. The above example would add a hediff anytime a pawn has two archotech legs.

	<requiredHediffs>
				<li>
					<hediff>ArchotechLeg</hediff>
					<minCount>2</minCount>
					<minSeverity>0</minSeverity>
				</li>
	</requiredHediffs>

* requiredHediffs - Contains the list and designations for what triggers the hediff being added. Multiple li entries will require all to be true to bestow the hediff.
* hediff - hediffDef or HediffResourceDef that is being checked for.
* minCount - numeric value that designates how many of the specific hediff must be present on the pawn to trigger the new hediff. Default is 1.
* minSeverity - Optional integer field that allows you to designate a minimum severity level necessary for the hediff to be added (I.E. 0.5 would require 0.5 severity of the specific hediff). Default is null as it is optional.
