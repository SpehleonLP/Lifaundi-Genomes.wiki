# Overview

A chemical emitter gene controls the injection of a particular chemical into the creature based upon data retrieved from some Locus within the creature.

The Locus is a data value controlled by the Kreatures executable ranging in value from 0.0 through to 1.0.

Every given time period the Locus is examined and compared against a number of settings defined in this gene. Depending upon the results of this comparison an amount of chemical can be injected.

# Example

	gene emitter = 
	{
		locus = { "creature", "always on" };
		chemical = boredom;
		sampleRate = 16;
		gain = .004;
		threshold = .5;
		digital = true;
	};

# Emitter Loci

| First Entry | Second Entry | Description |
| --- | --- | --- |
| `Organ` | `Clock Rate` | the clock rate is added to the organ's timer every biotick; if the timer exeeds 255 the organ processes; receptors related to organ clock rate run every biotick rather than when the organ processes.|
| | `Repair Rate` | read how fast the organ's STW approaches LTW |
| | `Injury` | lower the organ's STW |
| `Creature` | `Always On` | always 1.0.|
| | `Muscle Energy Used` | to be defined|
| | `Awake` | 1.0 if none of the below are true |
| | `Asleep` | 1.0 if sleeping |
| | `Dreaming` | 1.0 if processing instincts |
| | `Unconscious` | 1.0 if knocked out|
| | `Dead` | 1.0 if dead |
| `Reproductive` | `i am male` | has XY or ZZ chromosomes |
| | `i am female` | has XX or ZW chromosomes |
| | `i am fertile` | Receptor value `become fertile` is high enough to produce sperm |
| | `i am receptive` | Receptor value `become receptive` is high enough to produce eggs |
| | `i am pregnant` | Currently pregnant |
| | `Become Fertile` | Produce sperm (allow mating) |
| | `Become Receptive` | Produce eggs (allow mating) |
| | `Mutation Chance` | Increase odds that genes will mutate during mating|
| | `Mutation Degree` | Increase severity of mutations during mating |
| `Sensory` | `Crowdedness` | How many creatures can we see (logarithmic) |
| | `Coldness` | How cold is it? 0.0 = 22 C, 1.0 = -100 C |
| | `Hotness` | How hot is it? 0.0 = 22 C, 1.0 = 156 C |
| | `Brightness` | Level of light calculated from lights as well as sun |
| | `Sunshine` | Level of light based only on sun |
| | `Radiation` | Unused |
| | `Humidity` | Humidity level of room; water vapor molality divided by maximum water vapor molality |
| | `Air Quality` | mass of air (excluding steam) in room divided by mass of air that can be contained at standard pressure |
| | `Fluid Level` | 0.0 fluid is below -.5m from our center of mass, 1.0 fluid is above .5m from our center of mass |
| | `Slope Sine (Pos)` | Angle between gravity vector and normal vector. |
| | `Slope Sine (Neg)` | Angle between gravity vector and normal vector. |
| | `Wind Speed (Towards)` | 1.0 is 25 m/s. |
| | `Wind Speed (Away)` | 1.0 is 25 m/s. |
| `Root Loci` | `Hydrogen` | Water acidity |
| | `Hydroxide` | Alkaline level of water |
| | `Salt` | Salt concentration in water |
| | `Mineral` | Mineral concentration in water |
| | `Vitamin` | Vitamin concentration in water |
| | `Water` | Water level in the current sample |
| | `Nitrates` | Nitrate levels |
| | `Aeration` | How loose the soil is |
| | `Saturation` | How much water is in soil compared to how much could be. |
| `Drive` | 0-24 | Reads a particular drive level in the organism |
| `Pheremone` | 0-7 <img width=200/> | How much of a given pheremone to sensed in the world.<br>Organisms sum the pheremones of nearby organisms, less their own, and this value can be set via the corresponding pheremone receptor locus.  For a plant "nearby" is in the same room, for a creature "nearby" is something they can see.|
| `Smell` | 0-20 | How much of a given smell can be sensed in the current room.|
| `Involuntary` | 0-19  | 1.0 if we are executing a script with the message number 80+N, 0 otherwise.|
| `Script Flag` | 0-16  | 1.0 if the given flag was set, 0.0 otherwise. Used to tell us what gait is being used. |


# Chemical Information

Chemical Information

### Chemical
Defines the particular chemical that will be injected into the creature.
### SampleRate
Sample Rate indicates how often the emitter is processed and therefore how often the chemical will be injected into the creature. The higher the value the slower the rate. The emitter's timer is incremented by the clockrate of it's organ every tick; and when this timer value exceeds the value of SampleRate*255 the emitter executes and the timer is reset.
### Gain
Defines how much chemical will be injected into the creature. Note that this will increase the amount of chemical in the creature by the given amount, not replace it entirely. See the description of 'Emitter Type' above for the calculation used to work out the amount.
### Threshold
Defines how highly the locus must be firing for a chemical injection to occur. In the case of Digital emitters the signal from the locus must be greater than this threshold for the chemical to be injected. For Analogue emitters the signal is reduced by the amount of this threshold before calculating the gain. See the description of 'Emitter Type' above for the calculation used. 
### Digital
The chemical will be emitted at a constant amount if the locus amount is greater than a certain threshold if this option is checked. If it is unchecked then the emitter is analogue. This means that the chemical will be emitted to a value in proportion to the amount of locus. See below for details.
### Invert
The signal value used in all calculations in the emitter will be '255-signal' if this option is selected. This new signal value will then be used for all emitter calculations (including comparison against the threshold). For example the signal value of 170 described above will become 85 if this option is selected. 


# Formula
The formula for calculating the chemical delta for Analogue receptors is:

    Locus' = Invert? 1.0 - Locus : Locus;
    Chemical += Nominal + ((Locus' - Threshold) * Gain)

The formula for calculating the chemical delta for Digital emitters is:

    Locus' = Invert? 1.0 - Locus : Locus;
    Chemical += Nominal + ((Locus' - Threshold) * Gain)

# Notes

For the Locus `muscle energy used` or any of the `root loci` the value of the locus decreases based on emission strength.  For root loci this affects the soil.  
