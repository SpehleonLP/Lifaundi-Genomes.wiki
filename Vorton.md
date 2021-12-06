# Overview

Vortons are spin particles that can be used to bend and twist the [Texture](https://github.com/SpehleonLP/Lifaundi-Genomes/wiki/Texture) during generation.

# Example

	gene vorton = 
	{
		position = {0, 0, .5};
		axis = {1, 0, 2};

		scaling = 1;
		rotation = 1;
		dropoff_r = 1;
		dropoff_l = 1;
		mirror = false;
		channel = 4;
	};

# Markdown Information

### Position

Texture coordinates of vorton, each is a number from 0-1.0

### Axis

What axis the spin will take place on, this is normalized before it is used.

### Scaling

How strong the spin effect is, affects the torque of the rotation basically.

### Dropoff_r

How much effect reduces as distance to the radial axis increases. 

### Dropoff_l

How much effect reduces as distance to the particle increases.

### Mirror

Get absolute value of relative vertex position before calculating?

### Channel

Which texture layer to affect
