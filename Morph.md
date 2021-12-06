# Overview

Controls weights of shapekeys used when generating [Creature Mesh](https://github.com/SpehleonLP/Lifaundi-Genomes/wiki/Mesh) from mesh file.

# Example

	gene morph = 
	{
		part   = "head";
		morphTarget = 0; 
		weight	  = .5;
		whenAdult = true;
		whenChild = true;
	};

# Markup Information

### Part 

Must be one of: `Head`, `Body`, `Arms`, `Legs`, `Tail`, `Ears`, `Extra0`, `Extra1`

### morphTarget

Which morph target to use, 0-6. 

### Weight

How strongly to activate the given morph target.

### whenChild

Gene will only be active for child version of mesh

### whenAdult

Gene will only be active for adult version of mesh