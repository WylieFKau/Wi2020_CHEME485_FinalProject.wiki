Now you go into more detail. This section is for the reader who still wants more information and is willing to read still further. Here you discuss the reasons for making choices and the reasons for discarding alternatives. This is where you discuss any optimization that was done. You might also discuss non routine or unique computational aspects.

# 5.1 Catalytic Bed Reactor Optimization

The reaction rates for each of the 5 reactions present in the process are shown in Figure 4.1:

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/PR_components/Figures/ReactionRates.png)

<div align="center">Figure 4.1. The reaction rates for the formation of phthalic anhydride and maleic anhydride, as well as the combustion of PA, MA and o-xylene.</div>

<br>

where reaction 1 is the conversion of o-xylene (OXY) to phthalic anhydride (PA), the desired product, reaction 4 is the conversion of o-xylene to maleic anhydride (MA), a side-product, and reactions 2, 3, and 5 are the combustion reactions of PA, OXY, and MA, respectively.

The reactions were reorganized to find the rates of appearance of every component of the system. The rates of appearance represent the change in component flow rate with respect to mass of catalyst in the reactor. A Python script was used to solve the set of ordinary differential equations (ODEs) comprising these rates, as shown in Figure 4.2:

![](https://user-images.githubusercontent.com/32883685/76466044-149f6c00-63a4-11ea-84f0-c49634589b02.png)

<div align="center">Figure 4.2. The change in flow rate of each component present in the system with weight of catalyst. The curves were generated at 2.4atm and 573.15K</div>

<br>

The flow rates reach a maximum point and plateau when o-xylene runs out. The rates of change are impacted differently by changes in pressure and temperature - the ODE analysis was repeated for temperatures between 573.15K and 673.15K and pressures between 1 and 3 atm, constraints inherent to the catalyst. The optimal temperature and pressure were determined to be those that maximized PA production: 573.15K and 2.4atm. It is important to note that the above simulation assumes a constant pressure throughout the column. In reality, there exists a pressure drop across the length of a packed bed reactor. The optimal temperature is likely unaffected by the incongruity between the assumption and reality; the temperature-dependent behavior of the kinetics as determined by solving the ODEs stems from the reaction rate constants which have no pressure-dependent behavior. Further discussion of how the pressure drop is accounted for can be found in section 5.2.

The curves in Figure 4.2 above also indicate that the production of both PA and MA increase with catalyst weight at 573.15K and 2.4atm, up to a whopping 5.8 million kg. Targeting that weight is both impractical and economically unfeasible, but we can conclude that any increase in catalyst weight we can provide will increase product flow rate. As a result, we selected a fluidized bed reactor (FBR) over a packed bed reactor. FBRs are ideal for gas-solid reactions like ours because, given identical catalyst pellet sizes, the fluidization provides a greater catalytic surface area on which the reaction can take place [4].

# 5.2 Process Simulation

We used the Soave-Redlich-Kwong (SKR) cubic equation of state for our simulations. This was specified by the problem statement and is a reasonable choice because *According to Aspen, SKR gives reasonable results for all temperatures and pressures and is best for nonpolar or mildly polar mixtures such as hydrocarbons and light gases. This matches up well with the reactions in the phthalic anhydride plant as o-xylene is a hydrocarbon, oxygen is a light gas, phthalic anhydride and maleic anydride are mildly polar, and CO2 is a light gas.* **I can't find that document Chad mentioned, will look tmw and finish this section :)**

To expedite simulation, we split initial efforts into two components: designing the pre-reactor section and the post reactor section. Once designed, we combined the two situations (based on identical property/material sets and methods) by linking the process at Stream 5 in the PFD. To design the separation processes, we performed a First Level simulation using DTWSU columns and incorporated Aspen simulation design results into the inputs for the rigorous RADFRAC separation unit (Number of Trays, Reflux Ratio, Feed Tray, Reboiler Duty). Once the simulation converged consistently with a RADFRAC Separation Units, we incorporated a recycle stream. This at first proved to be quite challenging, as simulation resulted in an unreasonable buildup of O-xylene within the process, requiring the addition of Purge Stream 16 and re-designing the Separation Units, T-701/702. Once the simulation consistently converged, we performed a bivariate optimization - manipulating the Reactant Feed rates (Streams 1 and 3) with an objective function of minimizing flow rates within the process while maintaining the target Phthalic acid production rate. 

The problem statement recommended using an isothermal plug flow reactor with the given catalytic specifications to model the fluidized bed reactor. We used the pressure and temperatures recommended by the catalytic optimization (2.4 atm and 573.15K) and the reaction kinetics were specified as power law according to Fig 4.1. A pressure drop in the reactor of 1.5atm was selected to ensure the simulation coverged, and the initial pressure was set to be greater than 2.4atm (2.8atm) such that the optimal pressure was achieved in the middle of the column. Since bubbling fluidized bed reactors typically operate at velocities of 1-2 m/s (Widell, 2013), we took the volumetric flow in stream 6 and calculated the diameter required to achieve a velocity within that range using the cross-sectional area. The length of the reactor was then optimized by finding the shortest length required to react all but a trace amount of oxygen. This analysis resulted in a 4m diameter, 10m long reactor.

__Notes__

* Aspen is not capable of simulating the trio of specialized heat exchanger units specified in the Project description. For simulation purposes, we specified a single heat exchanger which cooled the organics to the desired conditions in Stream 7 and calculated the required heating/cooling duties separately based on fundamental thermodynamic principles (Appendix A.4).

__Shortcuts__

* A single "magic separator" unit was used, per project description, to separate the Dirty Air Stream from condensed organics. The project description specified that the VLE Separator unit was capable of separating 100% of the non-condensibles and 1% of the organics (O-xylene, Phthalic Acid, and Maleic Acid) from the liquid product stream. This exact a separation can only be simulated using a separator unit and specifying exact stream split fractions. 

* The pressure drop for the reactor was specified at 1.5atm in order to prevent the reactor from falling below the lowest recommended pressure of 1 atm. **Should we add any more detail about this, like how we could only get a reactor that was like a few inches long to not fall to vacuum? - I added a sentence or two above about how selecting that pressure drop aligns with our reactor optimization. Feels like it's better to motivate it with intention instead of trying not to fail. We can acknowledge that Ergun calculations don't indicate that this is a reasonable assumption, but that sort of invalidates our entire process/simulation if we aren't able to also provide the way in which we counteract it... so maybe we shouldn't ;)**

# Utility Selection and Allocation

A considerable amount of thought went in to minimizing the operating costs for heating/cooling equipment that required a process stream. 

First and foremost, it is necessary that our reactor remain at 400 C for isothermal operation to reach maximal conversion. All reactions present are extremely exothermic, with some side reactions of pure combustion as well and it is suggested by the project description to utilize HiTec, a molten salt heat transfer fluid, which can be utilized in a circulating loop to provide larger cooling abilities with less material (calculations regarding HiTec can be found in appendix A.2). The molten salt must remain at high temperatures throughout the cooling/heating loop in order to remain in a fluid phase, but must be cooled after reaching 400 C, post heat exchange with the reactor. This results in a secondary cooling duty required to prep the high temperature salt for recirculation, which can be satisfied by heating a water stream to create high pressure steam without the required costs associated with directly producing steam. We have assumed that all steam utilities can be satisfied by recycling energy acquired in cooling the molten salt coolant. The heating duty required by E-701 and E-702 is less than 10% of the energy generated as high pressure steam in cooling the reactor.

Second, we acknowledge we have several unique uses of fired heaters in our process. H-701, the fired heater responsible for prepping the process feed air, is listed as having no utility cost. To fuel H-701, we have decided to burn purge stream 16, which was a necessary inclusion for preventing the buildup of O-xylene in the system, even with a large recycle stream. Stream 6, which is a majority O-xylene, can be feed as a fuel to H-701 and combusted to more than cover the required heating duty (duty required by H-701 90% the available energy supplied in combustion of stream 16). In this way, we can offset profit losses in purging unused reactant by eliminating the utility cost associated with H-701. Details of this calculation can be found in appendix A.4. H-702 and H-703, are used as distillation column reboilers. While in most processes, distillation columns use heat exchangers with steam as an utility, fired heaters are appropriate in our case to reach the temperatures required to drive our heavy organics, Maleic Acid and Phthalic acid, to vaporize and drive the VLE separation occurring in T-701 and T-702. Streams 11 and 14 reflect this heating need, as both process streams are at temperatures above the temperature of high pressure steam and require a different heating mechanism. 

The above justifies the active decisions to eliminate utility costs for H-701, E-701, and E-703, reflected in the Itemized Utilities. 

