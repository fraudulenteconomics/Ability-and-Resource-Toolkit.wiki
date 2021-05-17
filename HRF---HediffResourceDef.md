The primary def for HRF, the resource def itself. Myriad features are possible with this extended hediffDef.

	<HediffResourceFramework.HediffResourceDef>
		<defName>FE_FusionReactor</defName>
		<label>fusion energy</label>
		<description>Energy from a spacer personal fusion reactor. Used to power compatible devices.</description>
		<hediffClass>HediffResourceFramework.HediffResource</hediffClass>
		<keepWhenEmpty>true</keepWhenEmpty>
		<isBad>false</isBad>
		<tendable>false</tendable>
		<makesSickThought>false</makesSickThought>
		<defaultLabelColor>(0.2,0.8,0.8)</defaultLabelColor>
		<showResourceBar>true</showResourceBar>
			<hideResourceAmount>false</hideResourceAmount>
			<backgroundBarColor>(0.1,0.1,0.1)</backgroundBarColor>
			<progressBarColor>(0.9,0.9,0.9)</progressBarColor>
			<resourceBarTextColor>(0.2,0.2,0.2)</resourceBarTextColor>
		<sendLetterWhenGained>true</sendLetterWhenGained>
		<letterType>PositiveEvent</letterType>
		<letterTitleKey>FE.FusionReactorGainedTitle</letterTitleKey>
		<letterMessageKey>FE.FusionReactorGainedMessage</letterMessageKey>
		<resourceGainPerAllDamages>5</resourceGainPerAllDamages>
		<resourceGainPerDamages>
			<damagedef>5</damagedef>
		</resourceGainPerDamages>
		<maxResourceCapacity>100</maxResourceCapacity>
		<initialResourceAmount>100</initialResourceAmount>
		<lifetimeTicks>10000</lifetimeTicks>
	</HediffResourceFramework.HediffResourceDef>     

This is the custom hediff def for the resources, including the new fields added.

* keepWhenEmpty - Boolean that allows a resource to have 0 value without being removed.
* showResourceBar - boolean that determines whether or not a visual gizmo will appear on the colonist's action bar. Warning, can be very resource intensive and not recommended for all resources.
* hideResourceAmount - boolean that hides the resource amount, similar to a normal hediff whose severity cannot be seen.
* backgroundBarColor - color setting for the background of the resource bar gizmo. Defaults to the game's default setting.
* resourceBarTextColor - color setting for the text used on the progress bar. Defaults to white.
* progressBarColor - color setting for the resource bar, defaults to the label color of the hediff.
* sendLetterWhenGained - boolean that determines if a letter should be sent when the hediff resource is applied to a colonist.
* letterType - accepts standard or modded letterType values.
* letterTitleKey - key value that is on the letter itself.
* letterMessageKey - key value that shows the description of the letter when the player examines it.
* resourceGainPerAllDamages - integer value for how much the resource is adjusted whenever any damage source affects the pawn. Accepts positive and negative values.
* resourceGainPerDamages list value for any damagedef for specific control of resource gained, can set individual values per <damageDef>5</damageDef> present.
* maxResourceCapacity - Integer value for baseline resource capacity, can be adjusted by any other resourceSettings source.
* initialResourceAmount - Integer value for what amount the resource should begin at once acquired.
* lifetimeTicks - float value for the number of ticks that a resource will persist on a pawn, at which point it is removed.