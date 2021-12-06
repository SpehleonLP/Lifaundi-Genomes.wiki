# Overview

Mesh genes control which 3D model is used to create the specific model for a creature.  The Mesh in the GLB file must have a name corresponding to the part being fetched.  The armature corresponding to the `Body` is used, but if an Armature is the child of a Mesh-part then those bones will override the bones in the `Body`, as will any animation keys they have.

# Example

	gene mesh = 
	{
		part = "tail";
		mesh = 0x0001; //0000 - FFFF
		weight = .5;
	};

# Markup Information

# Part

Must be one of: `Head`, `Body`, `Arms`, `Legs`, `Tail`, `Ears`, `Extra0`, `Extra1`

# Mesh

Number from 0000 to FFFF in hex. Specifies the mesh, filename must correspond to `creature.XXXX.glb`, where XXXX is the mesh number.  The upper and lower bytes mutate separately.  When there's a conflict the winner is randomly selected.

# Weight

Affects the probability of this gene being selected in event of a conflict
