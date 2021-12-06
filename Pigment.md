# Overview

Defines pigments used when coloring the generated [Texture](https://github.com/SpehleonLP/Lifaundi-Genomes/wiki/Texture), pigments are in CYMK color. Use [Promoters](https://github.com/SpehleonLP/Lifaundi-Genomes/wiki/Promoter) to adjust pigment during life.  Textures are only computed at birth.

# Example

	gene pigment =
	{
		index = 2; 
		color = "magenta";
		level = .5;
	};

# Markup Information

### Index

From 0-4, for which pigment to affect.

### Color

Must be one of: `Cyan` OR `Blue`; `Yellow`; `Red` OR `Magenta`; `Key` OR `Black`

### Level

Corresponds to how much of the color to add in, 0.0-1.0

# Formula

Used to create a matrix: `Color = PigmentMatrix * Texture`








	
