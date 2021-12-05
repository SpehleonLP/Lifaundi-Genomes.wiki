# Overview

A Promoter gene is like a receptor where the locus is the following gene.  If a Promoter follows a Promoter their effects multiply until they reach a non-Promoter gene. They can be used to reduce strength of receptors/emitters, alter reaction speeds, and a variety of other things.

# Example

	gene promoter = 
	{
		locus     = { "chemical", "muscle tissue" };
		threshold = .102;
		nominal   = 0;
		gain      = 1.0;
		invert    = true;
		digital   = true;
	};         

# Promoter Loci

| First Entry | Second Entry | Description |
| --- | --- | --- |
| `Gender` | `None` | No sex chromosomes detected |
| | `Male` | Has XY or ZZ chromosomes |
| | `Female` | Has XX or ZW chromosomes |
| | `Both` | Has both kinds of sex chromosomes |
| `Life Stage`<br><br><br><br><br><br><br><br> | `Embryo`<br>`Infant`<br>`Child`<br>`Adolescent`<br>`Youth`<br>`Adult`<br>`Old`<br>`Ancient` | Has the corresponding receptor value previously reached 1.0? |
| `Chemical` | chemical name | entry from chemical_list.txt |

# Information

### Threshold
Defines the level of the chemical that must exist before the given locus is activated. In the case of Digital promoters the amount of locus must be greater than this threshold before the promoter is active. For Analogue promoters the signal is reduced by the amount of this threshold before calculating the amount to stimulate the following gene by. See Formula below for the calculation used.

### Nominal
Defines the default or base value used to stimulate the locus. This what the locus will be set to if the amount of chemical is not greater than the threshold. 

### Gain 
Defines what the value of the locus will be set to in the case of a digital promoter or as a scaling factor for calculating the amount in an analog promoter. See Formula below for details.

### Invert 
If this is true then all adjustments to the base value of the promoter (ie. the Nominal amount) will reduce that base value. If cleared all adjustments will increase the base value.

### Digital 
The locus will be set to a constant amount if the chemical amount is greater than a certain threshold if this option is true. If it is unchecked then the promoter is analogue. This means that the locus will be set to a value in proportion to the amount of chemical. See below for details. 

# Formula
The formula for calculating the value that the locus will be set to for Analogue promoters is:

    Value = Nominal + (((ChemicalAmount - Threshold) * Gain) * R)

Where R is 1 if 'Invert' is `true` and -1 if it is `false`. So the nominal will be reduced or increased based upon this flag.

The formula for calculating the value that the locus will be set to for Digital promoters is:

    Value = Nominal + ((ChemicalAmount > Threshold ? Gain : 0) * R)

So if the chemical amount is greater than the threshold then the locus setting will be the Nominal amount increased or decreased by the Gain depending on the setting of 'R'. If it is not greater than the threshold then the locus setting will be equivalent to Nominal.