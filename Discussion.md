# 5.1 Catalytic Bed Reactor Optimization

There are five reactions present in this process as shown in Figure 5.1, three of which are combustion reactions [5].

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/Reactions.jpg)

<div align="center"><b>Figure 5.1:</b> Reactions for the formation of phthalic anhydride (1) and maleic anhydride (4) from o-xylene, as well as the combustion of PA (2), o-xylene (3), and MA (5).</div>

<br>

The reaction rates for each equation are shown below in Figure 5.2 [5].

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/PR_components/Figures/ReactionRates.png)

<div align="center"><b>Figure 5.2:</b> The reaction rates for the formation of phthalic anhydride and maleic anhydride, as well as the combustion of PA, MA and o-xylene.</div>

<br>

The reactions were reorganized to find the rates of appearance of every component of the system. The rates of appearance represent the change in component flow rate with respect to mass of catalyst in the reactor. A Python script was used to solve the set of ordinary differential equations (ODEs) comprising these rates, as shown in Figure 5.3:

![](https://user-images.githubusercontent.com/32883685/76466044-149f6c00-63a4-11ea-84f0-c49634589b02.png)

<div align="center"></b>Figure 5.3:</b> The change in flow rate of each component present in the system with weight of catalyst. The curves were generated at 2.4atm and 573.15K</div>

<br>

The flow rates reach a maximum point and plateau when o-xylene runs out. The rates of change are impacted differently by changes in pressure and temperature - the ODE analysis was repeated for temperatures between 573.15K and 673.15K and pressures between 1 and 3 atm, constraints inherent to the catalyst. The optimal temperature and pressure were determined to be those that maximized PA production: 573.15K and 2.4atm. It is important to note that the above simulation assumes a constant pressure throughout the column. In reality, there exists a pressure drop across the length of a packed bed reactor. The optimal temperature is likely unaffected by the incongruity between the assumption and reality; the temperature-dependent behavior of the kinetics as determined by solving the ODEs stems from the reaction rate constants which have no pressure-dependent behavior. Further discussion of how the pressure drop is accounted for can be found in section 5.2.

The curves in Figure 4.2 above also indicate that the production of both PA and MA increase with catalyst weight at 573.15K and 2.4atm, up to a whopping 5.8 million kg. Targeting that weight is both impractical and economically unfeasible, but we can conclude that any increase in catalyst weight we can provide will increase product flow rate. As a result, we selected a fluidized bed reactor (FBR) over a packed bed reactor. FBRs are ideal for gas-solid reactions like ours because, given identical catalyst pellet sizes, the fluidization provides a greater catalytic surface area on which the reaction can take place [4].

# 5.2 Process Simulation

*Process simulation flowsheet, stream tables, and results summary can be found in Appendix B - Process Simulation. The simulation file can be found in the repository at "FR_components/O_Xylene_plant_v5_final.apw".*

We used the Soave-Redlich-Kwong (SKR) cubic equation of state for our simulation. This was specified by the problem statement and was verified as an acceptable method by the property method selection assistant in Aspen for a hydrocarbon system that contains petroleum assays or pseudocomponents and is not at vaccum conditions. According to Aspen, SKR gives reasonable results for all temperatures and pressures and is best for nonpolar or mildly polar mixtures such as hydrocarbons and light gases. This matches up well with the reactions in the phthalic anhydride plant as o-xylene is a hydrocarbon, oxygen is a light gas, phthalic anhydride and maleic anydride are mildly polar, and CO2 is a light gas.

To expedite simulation, we split initial efforts into two components: designing the pre-reactor section and the post reactor section. Once designed, we combined the two situations (based on identical property/material sets and methods) by linking the process at Stream 5 in the PFD. To design the separation processes, we performed a First Level simulation using DTWSU columns and incorporated Aspen simulation design results into the inputs for the rigorous RADFRAC separation unit (Number of Trays, Reflux Ratio, Feed Tray, Reboiler Duty). Once the simulation converged consistently with a RADFRAC Separation Units, we incorporated a recycle stream. This at first proved to be quite challenging, as simulation resulted in an unreasonable buildup of O-xylene within the process, requiring the addition of Purge Stream 16 and re-designing the Separation Units, T-701/702. Once the simulation consistently converged, we performed a bivariate optimization - manipulating the Reactant Feed rates (Streams 1 and 3) with an objective function of minimizing flow rates within the process while maintaining the target Phthalic acid production rate. 

The problem statement recommended using an isothermal plug flow reactor with the given catalytic specifications to model the fluidized bed reactor. The reaction kinetics were specified as power law (Figure 5.2). We targeted the pressure and temperatures recommended by the catalytic optimization (2.4 atm and 573.15K). A pressure drop in the reactor of 1.5atm was selected to ensure the simulation coverged, and the initial pressure was set to be greater than 2.4atm (2.8atm) such that the optimal pressure was achieved in the middle of the column. While optimizing the process simulation in Aspen, it was found that product flow rate increased with temperature, up to the upper limit set by the catalyst (673.15K). The inconsistency between the optimal temperature calculated in section 5.1 and that found during simulation is likely due to the method used to determine the best temperature iteratively: the optimal temperature was that which caused the highest peak in phthalic anhydride, which corresponds with an optimal catalyst weight, not the actual catalyst weight in the reactor. The Python notebook provided a good starting point for operational parameters, but we recommend the parameters determined by optimization in the Aspen simulation.

Since bubbling fluidized bed reactors typically operate at velocities of 1-2 m/s, we took the volumetric flow in stream 6 and calculated the diameter required to achieve a velocity within that range using the cross-sectional area [6]. The calculation is shown in Appendix A.8. The length of the reactor was then optimized by finding the shortest length required to react all but a trace amount of oxygen. This analysis resulted in a 4m diameter, 10m long reactor.

__Notes__

* Aspen is not capable of simulating the trio of specialized heat exchanger units specified in the Project description. For simulation purposes, we specified a single heat exchanger which cooled the organics to the desired conditions in Stream 7 and calculated the required heating/cooling duties separately based on fundamental thermodynamic principles (Appendix A.4).
* We have intentionally included an "overshoot" in the amount of product produced by 20% (120,000 vs. 100,000 tonnes/year target) to account for unforeseeable losses. Both yearly production amounts result in a positive plant Net Present Value after 10 years of operation, so we have reported the more conservative simulation.
* All species specified in the project description and included in the simulation had property sets defined in the Aspen Plus V6 software and did not require further property definition. 

__Shortcuts__

* A single "magic separator" unit was used, per project description, to separate the Dirty Air Stream from condensed organics. The project description specified that the VLE Separator unit was capable of separating 100% of the non-condensibles and 1% of the organics (O-xylene, Phthalic Acid, and Maleic Acid) from the liquid product stream. This exact a separation can only be simulated using a separator unit and specifying exact stream split fractions. 

# 5.3 Utility Selection and Allocation

A considerable amount of thought went in to minimizing the operating costs for heating/cooling equipment that required a process stream. 

First and foremost, it is necessary that our reactor remain at isothermal conditions for operation. All reactions present are extremely exothermic, with some side reactions of pure combustion as well and it is suggested by the project description to utilize HiTec, a molten salt heat transfer fluid, which can be utilized in a circulating loop to provide larger cooling abilities with less material (calculations regarding HiTec can be found in appendix A.2). The molten salt must remain at high temperatures throughout the cooling/heating loop in order to remain in a fluid phase, but must be cooled after reaching the high process temperature, post heat exchange with the reactor. This results in a secondary cooling duty required to prep the high temperature salt for recirculation, which can be satisfied by heating a water stream to create high pressure steam without the required costs associated with directly producing steam. We have assumed that all steam utilities can be satisfied by recycling energy acquired in cooling the molten salt coolant. The heating duty required by E-701 and E-702 is less than 10% of the energy generated as high pressure steam in cooling the reactor.

Second, we acknowledge we have several unique uses of fired heaters in our process. H-701, the fired heater responsible for prepping the process feed air, is listed as having no utility cost. To fuel H-701, we have decided to burn purge stream 16, which was a necessary inclusion for preventing the buildup of O-xylene in the system, even with a large recycle stream. Stream 6, which is a majority O-xylene, can be feed as a fuel to H-701 and combusted to more than cover the required heating duty (duty required by H-701 90% the available energy supplied in combustion of stream 16). In this way, we can offset profit losses in purging unused reactant by eliminating the utility cost associated with H-701. Details of this calculation can be found in appendix A.4. H-702 and H-703, are used as distillation column reboilers. While in most processes, distillation columns use heat exchangers with steam as an utility, fired heaters are appropriate in our case to reach the temperatures required to drive our heavy organics, Maleic Acid and Phthalic acid, to vaporize and drive the VLE separation occurring in T-701 and T-702. Streams 11 and 14 reflect this heating need, as both process streams are at temperatures above the temperature of high pressure steam and require a different heating mechanism. 

The above justifies the active decisions to eliminate utility costs for H-701, E-701, and E-703, reflected in the Itemized Utilities. 

# 5.4 Economic Analysis

The cash flow summary in Table 4.5 of the Results section shows that we reach our payback period, the point at which our profit equals our initial investment, during year three of our plant operation, and our cumulative discounted cash flow is positive at the end of year three. At the end of year 10, which our problem statement gives as the lifetime of the plant, the cumulative discounted cash flow, or Net Present Value, of the plant is $108 million. Therefore, our analysis shows that our plant design is highly profitable.

Many assumptions were made in order to perform the cash flow analysis of our process due to lack of specification in the problem statement. One large assumption involved the cost of land where the plant would be built. The default land value in CAPCOST was used for lack of more relevant costing information. However if we were to perform a more rigorous estimation, we would need information on the desired location of the plant, the zones in which plants are allowed, and the amount of land required. Additionally, the salvage value at the end of the plant life was estimated using the CAPCOST default of 10% of the fixed capital investment.

To calculate the revenue from sales, the costs of phthalic anhydride and maleic anhydride from Intratec were assumed to apply to the purity of product which we were producing. It is possible that these prices would vary based on the purity of the product, particularly for maleic anhydride which is only required to be 95% pure. However, maleic anhydride is not our main source of revenue so the error in the calculated revenue of maleic anhydride should be at least an order of magnitude smaller than the overall revenue, meaning the overall impact of the error would be small.

The average operator salary was assumed to scale linearly with CEPCI for the sake of calculations, however it is noted in *Turton* [5] that operator salaries tend to increase at a faster rate than other plant costs, so it is likely that our estimate of the cost of operating labor is too low. However, this should not be a concern when considering the profitability of our plant because the scale of the profit is orders of magnitude larger than the scale of the error in the cost of operating labor.