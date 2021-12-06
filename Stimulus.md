# Overview

Stimulus genes control how the organism responds to things that effect it.

# Example

	gene stimulus = 
	{
		stimulus     = {"Action", "retreat", "any"};
		significance = .051;
		intensity    = 0;
		modulate     = false;
		detectIfAsleep = false;
		
		response     = { -.089 "crowded", .016 "loneliness", -.056 "fear" };
	};

# Stimuli

| Category | Event  | Detail |
| --- | --- | --- |
| `Action` | Second  | Description |
| `DoneToMe` | Second  | Description |
| `Feedback` | Second  | Description |
| `Somatic` | Second  | Description |
| `Navigation` | Second  | Description |
| `SmellPeak` | Second  | Description |
| `SmellTrough` | Second  | Description |
| `Miscellaneous`  <br><br><br><br><br><br>  | `Failed` <br> `Patience` <br> `Sleeping` <br> `Dreaming` <br> `Found Company`  <br> `Mated` | |
| `Script` | 0-32  | |

# Markdown Information

### Significance

How much should we pay attention to whatever caused the stimulus?

### Intensity

How strongly should the neuron, if any, corresponding to this stimulus be activated

### Modulate

Should the chemical adjustment be modulated by the strength of the stimulus?

## detectIfAsleep

If set to false the stimulus will not process if the creature is asleep.
