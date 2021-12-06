# Overview

Instincts are used before birth and during dreaming to train the neural network.

# Example

	gene Instinct =
	{
		attention       = "Food";
		decision        = "Eat";
		drive   	= "Hunger";
		reward  	= "-1.0";
		neurons		= { {0, 12}, {1, 12}, {3, 12}};
	};

# Markdown Information

### Attention

Entry from the category list, indicates what we are acting on

### Decision

Entry from the verb list, indicates what to do to it

### Drive

What drive should be affected?

### Reward

How should that drive change?

### Neurons

Other neurons that should be active during training, up to 3 {lobe, cell} pairs.  Can be left blank.

