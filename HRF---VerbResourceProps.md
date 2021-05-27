`<li Class="HediffResourceFramework.VerbResourceProps">`

This verb class is used to designate verbs that will utilize resources. The following examples show three main categories:

    <resourceSettings>
	    <li>
	    	<hediff>FE_ChargeBurstModule</hediff>
	    	<resourcePerUse>-2</resourcePerUse>
                <requiredForUse>true</requiredForUse>
	    	<disableIfMissingHediff>false</disableIfMissingHediff>
	    	<disableReason>Insufficient charge.</disableReason>
	    	<minimumResourcePerUse>2</minimumResourcePerUse>
	    	<postUseDelay>300</postUseDelay>
	    </li>
    </resourceSettings>
    <chargeSettings>
	    <li>
		    <hediffResource>FE_ChargeBurstModule</hediffResource>
		    <minimumResourcePerUse>2</minimumResourcePerUse>
		    <resourcePerCharge>2</resourcePerCharge>
		    <damagePerCharge>0.19</damagePerCharge>
		    <damageScaling>Scalar</damageScaling>
	    </li>
    </chargeSettings>
    <targetResourceSettings>
	    <li>
		    <hediff>FE_StimHediff</hediff>
		    <resourcePerUse>1</resourcePerUse>
		    <addHediffIfMissing>true</addHediffIfMissing>
		    <resetLifetimeTicks>true</resetLifetimeTicks>
		    <effectRadius>4.9</effectRadius>
		    <applyToPart>torso</applyToPart>
	    </li>
    </targetResourceSettings>

Each list item can hold one resource's settings, and each time the verb is used, each will be invoked. 

`<verbClass>HediffResourceFramework.Verb_ResourceSelf</verbClass>`

`<verbClass>HediffResourceFramework.Verb_ResourceTarget</verbClass>`

These values can be added to the verb to enable use of the aformentioned values. Note that ChargeSettings does **NOT** require either of these custom verb classes.

* hediff - defines the hediff resource used.
* resourcePerUse - defines the amount the resource is adjusted by, accepts positive and negative values. When burstCount is used, this number is adjusted for each round fired, not each verb used. 
* requiredForUse - When true, requires the hediff resource and amount to be available on the pawn. When false, will adjust the resource regardless of any other factors when the verb is used. Great for having nested resources to allow leveling systems.
* disableIfMissingHediff - prevents the verb from being used if the defined hediff resource is not present on the pawn.
* disableReason - adds a string message that displays when trying to use the verb when disabled.
* minimumResourcePerUse - defines the minimum amount of resource required for the verb to be active, typically should match the resourcePerUse value.
* postUseDelay - defines a number of ticks that must pass before the defined resource will apply its resourcePerSecond setting from most sources.

targetResourceSettings applies the list values when the unique verbs are used, applying to target on target and self on self.

* hediff - defines the resource to be applied.
* resourcePerUse - defines the amount of resource to be applied to the target. Accepts positive and negative values.
* addHediffIfMissing - boolean value, determines if the action can apply the hediff to a target that does not have it.
* resetLifetimeTicks - boolean value, determines if the duration of the hediff will be reset to its maximum value when the resource is applied again.
* effectRadius - integer value, determines the area of effect based on the target or the caster (centered on target if using Target verb, centered on caster if using Self verb)
* applyToPart - Accepts body part defs, allows specific application of the resource to a body part. Defaults to whole body.

Only 1 chargeSettings should be present on any given verb. This allows the verb used to gain increased damage based on defined parameters.

* hediffResource - defines the hediff resource used for the charge settings.
* minimumResourcePerUse - defines the offset at which charge count will be affected (I.E. if 2, will count in increments starting from 2 resource).
* resourcePerCharge - defines the amount of resource per "charge" increment.
* damagePerCharge - defines the value that damage is modified by. For flat, the raw value is added per charge. For linear and scalar, the amount is added on top of normal damage (so 0.19 is actually 1.19).
* damageScaling - accepts Flat, Linear, and Scalar values. Flat adds the value of damagePerCharge for each available charge. Linear increases the damage by 1 + the defined value in a linear fashion (simple interest). Scalar increases the damage by 1 + the defined value in a scaling fashion (compound interest).

`<li Class="HediffResourceFramework.HediffCompProperties_ChargeResource"/>`

This class must also be added when assigning a charge property to a verb granted via a hediff. Place it as a one-off in the hediff Comps per hediff with a charge property.