# Overview

Not much to say! its a chemical reaction!

# Example

gene reaction = 
{
	reactants = { 1 "water", 1 "air" };
	products = { 3 oxygen };
	rate = 1.4 sec;
};

# Markup Information

### Reactants

List of up to 4 <number> <chemical> Pairs. Chemical must be an entry from chemical_list.txt.

### Products

List of up to 4 <number> <chemical> Pairs. Chemical must be an entry from chemical_list.txt.

### Rate

Speed of the reaction at 100% reactant and 0% product; in practice it will be slower than this. Time units can use one of the following suffixes: `ms`, `sec`, `min`, `hrs`, `days`, `yrs`.  Alternatively it can use the token `MIN` or `MAX`.

# Formula

Rate of reaction is modulated by multiplying concentrations of all reactants.  As well as multiplying inverse concentrations of all products.  It is not possible to react if the product can't go anywhere; ergo if a reaction would cause the concentration of a product to go above 100% it will not happen. 
