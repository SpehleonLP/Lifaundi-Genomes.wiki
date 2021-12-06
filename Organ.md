# Overview

All biochemical type genes following an organ gene will be added to the organ, this includes concentrations, emitters and receptors. The organ's clockrate will change how often the contents execute; and when the organ's STW reaches 0 the organ will die, meaning all contained genes will not execute.

The same organ can appear in a genome multiple times, so the genes for an organ don't need to be clustered together.

# Example 

	gene organ =
	{
		id              = 27;
		clockRate       = 255;
		vulnerability   = .78;
		initLifeForce   = .5;
		biotickStart    = 116;
		atpDamageCoeff  = .5;
	};

# Markup Information

### Id

Id number corresponding to the organ from 0-255; used to determine what organ genes are referring to the same organ.  Id numbers being sparsely populated doesn't negatively affect performance.

### ClockRate

Initial clock rate; the organ processes at the speed ClockRate/255. Can be changed by receptors. 

### Vulnerability

Amount injury lowers the organ's STW by. STW and LTW move toward each other every tick, when LTW is 0 the organ dies.  

### initLifeForce

Organ's initial LTW.  STW and LTW move toward each other every tick, when LTW is 0 the organ dies.  

### BiotickStart

Related to clock rate, used to control when different organs start up. StartPriority = (255 - BiotickStart) / (ClockRate)  

### atpDamageCoeff

Amount that the organ is damaged each tick that ATP is 0.

