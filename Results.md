4.1 Catalytic Bed Reactor Optimization

The reaction rates for each of the 5 reactions present in the process are shown in Figure 4.1:

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/PR_components/Figures/ReactionRates.png)

<div align="center">Figure 4.1. The reaction rates for the formation of phthalic anhydride and maleic anhydride, as well as the combustion of PA, MA and o-xylene. </div>

where reaction 1 is the conversion of o-xylene (OXY) to phthalic anhydride (PA), the desired product, reaction 4 is the conversion of o-xylene to maleic anhydride (MA), a side-product, and reactions 2, 3, and 5 are combustion reactions of PA, OXY, and MA, respectively.

The reactions were reorganized to find the rates of appearance of every component of the system. The rates of appearance represent the change in component flow rate with mass of catalyst in the reactor. A Python script was used to solve the set of ODE's comprising these rates using a basis of 1000kmol/hr total inlet flow rate and select initial mole fractions indicative of the problem statement:

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/PR_components/Figures/ODEsolve.PNG)

The flow rates reach a maximum point and plateau when the o-xylene runs out. The rates of change are impacted differently by changes in pressure and temperature - the process above was repeated for temperatures between 573.15K and 673.15K and pressures between 1 and 3 atm, constraints inherent to the catalyst.

![](https://user-images.githubusercontent.com/32883685/76464983-216f9000-63a3-11ea-9f9d-e079898079d7.jpeg)