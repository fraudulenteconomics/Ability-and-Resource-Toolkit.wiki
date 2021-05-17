This snippet can be added to any HediffResourceDef to allow it to generate a shield.

	<shieldProperties>
		<absorbMeleeDamage>true</absorbMeleeDamage>
		<absorbRangeDamage>true</absorbRangeDamage>
		<maxAbsorb>25</maxAbsorb>
		<damageAbsorbedPerResource>1</damageAbsorbedPerResource>
		<postDamageDelay>600</postDamageDelay>
		<cannotUseVerbType>none</cannotUseVerbType>
		<shieldColor>(254, 254, 254)</shieldColor>
		<resourceConsumptionPerDamage>10</resourceConsumptionPerDamage>
	</shieldProperties>


* absorbMeleeDamage - boolean value that determines if melee attacks are absorbed.
* absorbRangeDamage - boolean value that determines if ranged attacks are absorbed.
* maxAbsorb - integer value that determines how much damage is absorbed per attack, the remainder will be applied to the pawn normally. 
* damageAbsorbedPerResource - integer value that determines how much damage is absorbed per resource, so 0.5 would consume 2 resource per 1 damage, and 2 would consume 0.5 resource per 1 damage. Exclusive with `resourceConsumptionPerDamage`.
* resourceConsumptionPerDamage - integer value that determines how much resource is removed when any damage source is taken and absorbed. Whether it is a scratch or a doomsday rocket, it will be absorbed for the flat amount.
* postDamageDelay - integer value for the number of ticks that need to pass before any resourcePerSecond values will affect the resource.
* cannotUseVerbTypes - accepts Melee, Range, Both, None values, locks out the specified verb types when the shield is present.
* shieldColor - Color value that allows the shield bubble to be colored.