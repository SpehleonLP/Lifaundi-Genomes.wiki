# Overview

A chemical receptor gene allows a Locus within the genome to be changed based upon the level of a chemical.

The chemical associated with the receptor is constantly monitored to see if it surpasses a given threshold. When that threshold is reached a formula is calculated from the chemical amount and the result is applied to the Locus selected.

# Example

	gene receptor = 
	{
		chemical  = "Antigen 1";
		locus     = { "organ", "injury" };
		threshold = 0;
		nominal   = 0;
		gain      = .227;
		invert    = false;
		digital   = false;
	}; 

# Receptor Loci

| First Entry | Second Entry | Description |
| --- | --- | --- |
| `Organ` | `Clock Rate` | the clock rate is added to the organ's timer every biotick; if the timer exeeds 255 the organ processes; receptors related to organ clock rate run every biotick rather than when the organ processes.|
| | `Repair Rate` | sets how fast the organ's STW approaches LTW |
| | `Injury` | lower the organ's STW |
| `Creature` | `Height` | change how tall the creature is.|
| | `Set Death Clock` | Set the death clock to the max of it's current value and the value of the receptor. The death clock reduces by 1 every biotick and when it hits 0 the creature dies. |
| | `Die If One`<br>`Die If Zero`<br>`Die If Non-Zero` | Death stops processing biology, and triggers script 66 |
| `Life Stage`<br><br><br><br><br><br><br><br> | `Embryo`<br>`Infant`<br>`Child`<br>`Adolescent`<br>`Youth`<br>`Adult`<br>`Old`<br>`Ancient` | Triggers script 67 (aged) |
| `Reproductive` | `Become Fertile` | Produce sperm (allow mating) |
| | `Become Receptive` | Produce eggs (allow mating) |
| | `Mutation Chance` | Increase odds that genes will mutate during mating|
| | `Mutation Degree` | Increase severity of mutations during mating |
| `Drive` | 0-24 | Sets a particular drive level in the organism |
| `Pheremone` | 0-7 <img width=200/> | How much of a given pheremone to output into the world.<br>Organisms sum the pheremones of nearby organisms, less their own, and this value can be read via the corresponding pheremone emitter locus.  For a plant "nearby" is in the same room, for a creature "nearby" is something they can see.|
| `Involuntary` | 0-19  | Where 'n' is a number from 0 through to 7. Sends a script message with the message number 80+N, this can be silenced by setting the latency of the involuntary action via script.|

# Chemical Information

### Chemical
Defines the particular chemical that will be monitored by the receptor. Names correspond to chemical_list.txt

### Threshold
Defines the level of the chemical that must exist before the given locus is activated. In the case of Digital receptors the amount of chemical must be greater than this threshold before the locus is activated. For Analogue receptors the signal (ie. amount of chemical) is reduced by the amount of this threshold before calculating the amount to stimulate the locus by. See Formula below for the calculation used.

### Nominal
Defines the default or base value used to stimulate the locus. This what the locus will be set to if the amount of chemical is not greater than the threshold. 

### Gain 
Defines what the value of the locus will be set to in the case of a digital receptor or as a scaling factor for calculating the amount in an analog receptor. See Formula below for details.

### Invert 
If this is true then all adjustments to the base value of the receptor (ie. the Nominal amount) will reduce that base value. If cleared all adjustments will increase the base value.

### Digital 
The locus will be set to a constant amount if the chemical amount is greater than a certain threshold if this option is true. If it is unchecked then the receptor is analogue. This means that the locus will be set to a value in proportion to the amount of chemical. See below for details. 

# Formula
The formula for calculating the value that the locus will be set to for Analogue receptors is:

    R = Nominal + (((ChemicalAmount - Threshold) * Gain) * R)

Where R is 1 if 'Output Reduces with increased stimulation' is not checked and -1 if it is checked. So the nominal will be reduced or increased based upon this flag.

The formula for calculating the value that the locus will be set to for Digital receptors is:

    R = Nominal + ((ChemicalAmount > Threshold ? Gain : 0) * R)

So if the chemical amount is greater than the threshold then the locus setting will be the Nominal amount increased or decreased by the Gain depending on the setting of 'R'. If it is not greater than the threshold then the locus setting will be equivalent to Nominal.