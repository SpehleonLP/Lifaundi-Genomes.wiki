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
| `Action` | Entry from verb list  | Entry from category list |
| `DoneToMe` | Entry from verb list  | Entry from category list |
| `Feedback` <br> <br> <br> <br> <br> <br> <br> <br> <br> <br> <br> <br> <br> | `Reward` <br> `Punish` <br> `Yes` <br> `No` <br> `Speech` <br> `NewWord`  <br> <br> <br> <br> <br> <br> <br> <br>  | `Something` <br> `Player` <br> `Creature` <br> `Sibling` <br> `Parent` <br> `MyChild` <br> `MyGenus` <br> `MyGenusAndSex` <br> `MyGenusOppSex` <br> `Stopped` <br> `Moving` <br> `CarriedByMe` <br> `CarriedBySomeone` |
| `Somatic` | 0-19  | (Involuntary Action) |
| `Navigation` <br><br><br><br><br><br><br><br><br><br><br><br><br> | `Bonk` <br> `Approach Edge` <br> `Retreat Edge` <br> `Fall` <br> `Impact` <br> `Teleport` <br> `Go Nowhere` <br> `Go In` <br> `Go Out` <br> `Go Up` <br> `Go Down` <br> `Go Left` <br> `Go Right`  | |
| `SmellPeak` | 0-19  | |
| `SmellTrough` | 0-19  |  |
| `Miscellaneous`  <br><br><br><br><br><br>  | `Failed` <br> `Patience` <br> `Sleeping` <br> `Dreaming` <br> `Found Company`  <br> `Mated` | |
| `Script` | 0-32  | |

# Markdown Information

### Significance

How much should we pay attention to whatever caused the stimulus?

### Intensity

How strongly should the neuron, if any, corresponding to this stimulus be activated

### Modulate

Should the chemical adjustment be modulated by the strength of the stimulus?

### detectIfAsleep

If set to false the stimulus will not process if the creature is asleep.
