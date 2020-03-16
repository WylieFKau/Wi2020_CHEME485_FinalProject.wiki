Now you go into more detail. This section is for the reader who still wants more information and is willing to read still further. Here you discuss the reasons for making choices and the reasons for discarding alternatives. This is where you discuss any optimization that was done. You might also discuss non routine or unique computational aspects.

Catalytic Bed Reactor Optimization

The reaction rates for each of the 5 reactions present in the process are shown in Figure 4.1:

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/PR_components/Figures/ReactionRates.png)

<div align="center">Figure 4.1. The reaction rates for the formation of phthalic anhydride and maleic anhydride, as well as the combustion of PA, MA and o-xylene.</div>

<br>

where reaction 1 is the conversion of o-xylene (OXY) to phthalic anhydride (PA), the desired product, reaction 4 is the conversion of o-xylene to maleic anhydride (MA), a side-product, and reactions 2, 3, and 5 are combustion reactions of PA, OXY, and MA, respectively.

The reactions were reorganized to find the rates of appearance of every component of the system. The rates of appearance represent the change in component flow rate with respect to mass of catalyst in the reactor. A Python script was used to solve the set of ordinary differential equations (ODEs) comprising these rates, as shown in Figure 4.2:

![](hhttps://user-images.githubusercontent.com/32883685/76466044-149f6c00-63a4-11ea-84f0-c49634589b02.png)

<div align="center">Figure 4.2. The change in flow rate of each component present in the system with weight of catalyst. The curves were generated at 2.4atm and 573.15K</div>

<br>

The flow rates reach a maximum point and plateau when the o-xylene runs out. The rates of change are impacted differently by changes in pressure and temperature - the ODE analysis was repeated for temperatures between 573.15K and 673.15K and pressures between 1 and 3 atm, constraints inherent to the catalyst. The maximum outlet flow rate of optimal temperature of 2.4 atm and 573.15K were determined.

# Utility Selection and Allocation

A considerable amount of thought went in to minimizing the operating costs for heating/cooling equipment that required a process stream. 

First and foremost, it is necessary that our reactor remain at 400 C for isothermal operation to reach maximal conversion. All reactions present are extremely exothermic, with some side reactions of pure combustion as well and it is suggested by the project description to utilize HiTec, a molten salt heat transfer fluid, which can be utilized in a circulating loop to provide larger cooling abilities with less material (calculations regarding HiTec can be found in appendix A.2). The molten salt must remain at high temperatures throughout the cooling/heating loop in order to remain in a fluid phase, but must be cooled after reaching 400 C, post heat exchange with the reactor. This results in a secondary cooling duty required to prep the high temperature salt for recirculation, which can be satisfied by heating a water stream to create high pressure steam without the required costs associated with directly producing steam. We have assumed that all steam utilities can be satisfied by recycling energy acquired in cooling the molten salt coolant. The heating duty required by E-701 and E-702 is less than 10% of the energy generated as high pressure steam in cooling the reactor.

Second, we acknowledge we have several unique uses of fired heaters in our process. H-701, the fired heater responsible for prepping the process feed air, is listed as having no utility cost. To fuel H-701, we have decided to burn purge stream 16, which was a necessary inclusion for preventing the buildup of O-xylene in the system, even with a large recycle stream. Stream 6, which is a majority O-xylene, can be feed as a fuel to H-701 and combusted to more than cover the required heating duty (duty required by H-701 90% the available energy supplied in combustion of stream 16). In this way, we can offset profit losses in purging unused reactant by eliminating the utility cost associated with H-701. Details of this calculation can be found in appendix A.4. H-702 and H-703, are used as distillation column reboilers. While in most processes, distillation columns use heat exchangers with steam as an utility, fired heaters are appropriate in our case to reach the temperatures required to drive our heavy organics, Maleic Acid and Phthalic acid, to vaporize and drive the VLE separation occurring in T-701 and T-702. Streams 11 and 14 reflect this heating need, as both process streams are at temperatures above the temperature of high pressure steam and require a different heating mechanism. 

The above justifies the active decisions to eliminate utility costs for H-701, E-701, and E-703, reflected in the Itemized Utilities. 

