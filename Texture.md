# Overview

Used to create a procedural texture for a mesh, the mesh's texture is layered on top of this one. Quite similar to a [Receptor](https://github.com/SpehleonLP/Lifaundi-Genomes/wiki/Receptor) But it uses mesh properties instead of chemicals. Only runs at birth.

# Example

	gene texture = 
	{
	// exact meaning to be decided. 
		input = 0; 
		inputChannel = 0;
		output = 0; 
		outputChannel = 0;
		
		threshold = .5;
		nominal = .1;
		gain = .2;
		digital = true;
		clamp = true;
	};

# Markdown Information

### Threshold
Defines the level of the property that must exist before the given locus is activated. In the case of Digital textures the amount of property must be greater than this threshold before the locus is activated. For Analogue textures the signal is reduced by the amount of this threshold before calculating the amount to stimulate the locus by. See Formula below for the calculation used.

### Nominal
Defines the default or base value used to affect generation. This what the affect will be set to if the amount of property is not greater than the threshold. 

### Gain 
Defines what the value of the locus will be set to in the case of a digital texture or as a scaling factor for calculating the amount in an analog texture. See Formula below for details.

### Invert 
If this is true then all adjustments will reduce that base value. If cleared all adjustments will increase the base value.

### Digital 
The locus will be set to a constant amount if the chemical amount is greater than a certain threshold if this option is true. If it is unchecked then the receptor is analogue. This means that the locus will be set to a value in proportion to the amount of chemical. See below for details. 

# Formula
The formula for calculating the value that the locus will be set to for Analogue receptors is:

    R = Nominal + (((Property - Threshold) * Gain) * R)

Where R is 1 if 'Invert' is `true` and -1 if it is `false`. So the nominal will be reduced or increased based upon this flag.

The formula for calculating the value that the locus will be set to for Digital receptors is:

    R = Nominal + ((Property > Threshold ? Gain : 0) * R)

So if the chemical amount is greater than the threshold then the locus setting will be the Nominal amount increased or decreased by the Gain depending on the setting of 'R'. If it is not greater than the threshold then the locus setting will be equivalent to Nominal.
