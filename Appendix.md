# Table of Contents

## Appendix A - Calculations
### A.1 - Calculation: Boiler Feed Water (BFW) $/GJ when used as a cooling utility
### A.2 - Calculation: HiTec Molten Salt $/GJ when used as a cooling utility
### A.3 - Calculation: the Heating/Cooling duty required by the specialized 3 phase condenser unit (E-702a/b/c)
### A.4 - Calculation: Stream 16 Purge as H-701 Utility
### A.5 - Calculation: Number of operators and cost of operating labor
### A.6 - Calculation: Cost of waste treatment
### A.7 - Calculation: Equivilent annual operating cost
### A.8 - Calculation: Velocity through the reactor
## Appendix B - Process Simulation
### B.1 - Aspen Flowsheet
### B.2 - Aspen Results Stream Table 
<br>
<br>

***

# Appendix A - Calculations

## A.1 - Calculation: Boiler Feed Water (BFW) $/GJ when used as a cooling utility

*Assume that BFW used for cooling is vaporized when brought into contact with the relevant heat transfer surface in the heat exchanger. Therefore, the only energy transfer is used for vaporization of the BFW.* 

From *Turton* BFW at 115 C costs $2.45/tonne. 
From *NIST* water at 115 C has an enthalpy of vaporization of 40.65 kJ/mol.

<img src="https://latex.codecogs.com/gif.latex?BFW&space;\frac{\$}{GJ}&space;=&space;2.45&space;\frac{\$}{tonne}&space;/(40.65\frac{kJ}{mol}\div&space;18\frac{g}{mol}*1E-06\frac{GJ}{kJ}&space;*&space;1E06&space;\frac{g}{tonne})&space;=&space;1.08&space;\frac{\$}{GJ}" title="BFW \frac{\$}{GJ} = 2.45 \frac{\$}{tonne} /(40.65\frac{kJ}{mol}\div 18\frac{g}{mol}*1E-06\frac{GJ}{kJ} * 1E06 \frac{g}{tonne}) = 1.08 \frac{\$}{GJ}" />

## A.2 - Calculation: HiTec Molten Salt $/GJ when used as a cooling utility

Thermodynamic and physical properties of HiTec from source [2].
Price of HiTec from source [3].

Freezing point of HiTec Molten salt: 142 C. <br>
Reactor Temperature: 400 C. 

*Assume that the high temperature is the Reactor Temperature and that the low temperature is 160 C, high enough above the freezing point to maintain fluid properties.* 

High temperature [400 C] Total Heat: 651.28 kJ/kg <br>
Low temperature [160 C] Total Heat: 279.12 kJ/kg <br>
Cooling ability in Low-High temperature transition: 0.00037216 GJ/kg <br>
Cooling duty required by reactor (from simulation): 345.5555556 GJ/hr, 2764444.44 GJ/yr  <br>

Price of HiTec: $1.40/kg (Price originally $0.93 in 2008 at time of source publication, scaled by CEPCI to present day value).

*Assume that the HiTec salt circulates through the system, is heated and cooled, 4 times per hour. Assume that the HiTec must be replaced twice per year due to fouling, contamination, degradation of the material.*

Mass of HiTec Required in loop:<br>
<img src="https://latex.codecogs.com/gif.latex?\frac{345.56\frac{GJ}{hr}}{372.16\frac{kJ}{kg}}*\frac{1hr}{4&space;circulations}&space;=&space;232128.4&space;kg" title="\frac{345.56\frac{GJ}{hr}}{372.16\frac{kJ}{kg}}*\frac{1hr}{4 circulations} = 232128.4 kg" /><br>

Material cost of HiTec per Year:<br>
<img src="https://latex.codecogs.com/gif.latex?232128.4&space;kg&space;*&space;2&space;\frac{replacements}{yr}*0.93&space;\frac{\$}{kg}&space;=&space;647745.52&space;\frac{\$}{yr}" title="232128.4 kg * 2 \frac{replacements}{yr}*0.93 \frac{\$}{kg} = 647,745.52 \frac{\$}{yr}" /> <br>

Cost per GJ:<br>

<img src="https://latex.codecogs.com/gif.latex?\frac{647745.52&space;\frac{\$}{yr}}{2764444.44&space;\frac{GJ}{yr}}&space;=&space;0.23&space;\frac{\$}{GJ}" title="\frac{647745.52 \frac{\$}{yr}}{2764444.44 \frac{GJ}{yr}} = 0.23 \frac{\$}{GJ}" /><br>

## A.3 - Calculation: the Heating/Cooling duty required by the specialized 3 phase condenser unit (E-702a/b/c)

*Assume that the cooling duty is defined by the requirements of the desublimation of organic components and cooling of the gaseous non-organics in Stream 6 to the conditions of Stream 7. Assume that the heating duty required in melting the solid organics is dictated by the enthalpy of fusion for each component.*

Heat of Sublimation for relevant organics, from *NIST*:
* Phthalic anhydride: 0.09 GJ/kmol
* Maleic anhydride: 0.08 GJ/kmol
* O-xylene: 0.06 GJ/kmol

Heat of Fusion for relevant organics, from *NIST*:
* Phthalic anhydride: 0.023 GJ/kmol
* Maleic anhydride: 0.0135 GJ/kmol
* O-xylene: 0.0136 GJ/kmol

Specific Heat of Non-condensibles, from *NIST*:
* H2O: 74.5 kJ/(kmol*K)
* N2: 1 kJ/(kmol*K)
* CO2: 1 kJ/(kmol*K)
* O2: 1 kJ(kmol*K)

Component Flowrates (Stream 6):
* PA: 91.68 kmol/hr
* MA: 61.8 kmol/hr
* Oxy: 188.63 kmol/hr
* O2: 0 kmol/hr
* N2: 2979.6 kmol/hr
* H2O: 536.404 kmol/hr
* CO2: 398.489 kmol/hr

Cooling Duty Required for Desublimation:
* PA -8.2512 GJ/hr
* MA -4.944 GJ/hr
* OXY -11.3178 GJ/hr

Cooling Duty Required for Noncondensibles:
* O2: 0 GJ/hr
* N2: -0.864084 GJ/hr
* H2O: -11.58900842 GJ/hr
* CO2: -0.11556181 GJ/hr

Heating Duty required for Melting the condensed solids		
* PA: 2.10864 GJ/hr
* MA: 0.8343 GJ/hr
* OXY: 2.565368 GJ/hr

**Net Cooling Duty: -37.08165423 GJ/hr**
	
**Net Heating Duty: 5.508308 GJ/hr**

*Assume that the excess heat gained through cooling can be harnessed to offset all required heating duty. Transfer facilitated by a working fluid.*

**E-702a/b/c Cooling Duty: 37 GJ/hr**

## A.4 - Calculation: Stream 16 Purge as H-701 Utility

Flowrate of O-xylene in Stream 16: 9.337 kmol/hr.

From *Nist*, Enthalpy of Combustion is 4552 kJ/mol released. 

<a href="https://www.codecogs.com/eqnedit.php?latex=9.337&space;\frac{kmol}{hr}*4552\frac{kJ}{mol}*1000\frac{mol}{kmol}*1E-6\frac{GJ}{kJ}&space;=&space;42.5&space;\frac{GJ}{hr}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?9.337&space;\frac{kmol}{hr}*4552\frac{kJ}{mol}*1000\frac{mol}{kmol}*1E-6\frac{GJ}{kJ}&space;=&space;42.5&space;\frac{GJ}{hr}" title="9.337 \frac{kmol}{hr}*4552\frac{kJ}{mol}*1000\frac{mol}{kmol}*1E-6\frac{GJ}{kJ} = 42.5 \frac{GJ}{hr}" /></a>

Actual duty required by H-701: 38 GJ/hr.

<a href="https://www.codecogs.com/eqnedit.php?latex=38\div&space;42*100\%&space;=&space;90\%" target="_blank"><img src="https://latex.codecogs.com/gif.latex?38\div&space;42*100\%&space;=&space;90\%" title="38\div 42*100\% = 90\%" /></a>

__Using the O-xylene purge as a fuel gas for H-701 can supply more than the energy required, accounting for reasonable losses in process pipe leaks, etc... which may reduce the amount of fuel gas supplied or the efficiency of heat transfer from the heater to the process stream.__ 

## A.5 - Calculation: Number of operators and cost of operating labor

From *Turton* Eqautions 8.3 and 8.4,

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/Turton83.png)
![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/Turton84.png)

we can perform the following calculations to find the required number of operators and the total cost of operating labor for our plant.

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/C_OLsummary.png)

## A.6 - Calculation: Cost of waste treatment

The following equation was given in the problem statement to calculate the cost of treating the dirty air stream:

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/EqWT.png)

where V_tot is the total volume of the dirty air stream and x_or is the mole fraction of organics in the stream. Since the dirty air stream is assumed to be the only treated waste stream, the cost of waste treatment can then be calculated as follows,

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/CalcWT.png)

giving a cost of waste treatment of **$1.14 million**. This calculation assumes that, due to the relatively low temperature and pressure of the air stream, the ideal gas law can be applied to calculate the volumetric flow rate of the stream.

## A.7 - Calculation: Equivilent annual operating cost

From *Turton*, the equation that calculation the EAOC is Equation 10.3, shown below: <br>

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/EAOC_eqn.jpg)

where (A/P,i,neq) is from Equation 9.13: <br>

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/CapitalRecoveryFactor.jpg)

The problem statement specified that the after-tax internal hurdle rate, *i*, is 9%, and that each piece of equipment has a lifetime equal to that of the plant (*neq* = 10 years). The yearly operating costs, *YOC*, are based on the itemized utilities found in Table 4.2, and their total capital investments from the grassroots costs in Table 4.3. The EAOC for C-701 includes the cost of the driver, D-701. The excel sheet calculation, which can be found [here](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/Economics/EAOC.xlsx) , is shown below: <br>

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/EAOC_calc.jpg)

# A.8 - Velocity through the reactor

The velocity of the gas traveling through the reactor is calculated by dividing the volumetric flow in Stream 7 (Fig. 4.1) flowing into the reactor by the cross-sectional area of the reactor. <br>

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/Velocity.jpg)

Bubbling fluidized bed reactors typically operate at velocities of 1-2 m/s [6]. <br> 

# Appendix B - Process Simulation

The final process simulation can be found in our repository at "FR_Components/O_xylene_plant_v5_final.apw". All results displayed below were produced with the above simulation file.

## B.1 - Aspen Flowsheet

<img width="1181" alt="Screen Shot 2020-03-17 at 10 44 38 AM" src="https://user-images.githubusercontent.com/58531398/76886071-7563f400-683d-11ea-91b2-664c7c404122.png">

## B.2 - Aspen Aspen Results Stream Table 

<img width="1184" alt="Screen Shot 2020-03-17 at 10 46 48 AM" src="https://user-images.githubusercontent.com/58531398/76885566-a8f24e80-683c-11ea-83ed-2258619a2499.png">

## B.3 - Results Summary

<img width="562" alt="Screen Shot 2020-03-17 at 10 59 18 AM" src="https://user-images.githubusercontent.com/58531398/76886690-63368580-683e-11ea-8bc5-5de375094c98.png">

<img width="560" alt="Screen Shot 2020-03-17 at 11 00 12 AM" src="https://user-images.githubusercontent.com/58531398/76886759-7ba6a000-683e-11ea-84c6-2def751df5fc.png">

