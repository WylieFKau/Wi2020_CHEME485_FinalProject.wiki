# 4.1 Process Flow Diagram

The process flow diagram (PFD) is displayed in Figure 4.1 below.

![PFD](https://user-images.githubusercontent.com/32883685/76558462-96ea6780-645a-11ea-844c-b43d590fd193.png)
![Stream_Tables](https://user-images.githubusercontent.com/32883685/76558492-a2d62980-645a-11ea-9b5a-23eae9f1b25a.PNG)
<div align="center"><b>Figure 4.1:</b> The entire process from o-xylene and air feed to phthalic anhydride and maleic anhydride process is detailed. The PFD includes all equipment, controls and raw materials necessary, as well as a detailed tabulation of each stream. </div> <br>

The proposed process can be split into 5 sections: feed preparation, reaction, separations, recycle, and environmental controls.

## 4.1.1 Feed Preparation

The feed to the process has two components: air and o-xylene. Air, assumed to be 78% nitrogen, 21% oxygen, and 1% carbon dioxide, enters in stream 1 at room temperature (25&deg;C) and atmospheric pressure (1atm). The air is heated in fired heater H-701, which combusts the o-xylene purge (Stream 16) as a fuel source. O-xylene enters in steam 3 in pure liquid form at 100&deg;C and 1.1 bar. The reaction takes place in the gas phase, so the o-xylene feed is vaporized in heat-exchanger E-701, using medium pressure steam. The two components are combined and then fed to compressor C-701. The outlet stream from the compressor, now at 2.8 atm, is fed directly into the reactor.
<br>
<br>
A ratio controller is used to supply air such that the concentration of o-xylene after the addition of the recycle (4.1.4) never drops below the upper flammability limit (6 mol%) and never exceeds the 10 mol% limit imposed by the catalyst in the reactor. 
<br>
<br>

## 4.1.2 Reaction
The process utilizes a fluidized bed reactor (R-101) packed with the new catalyst. The reactor is isothermal, operating at 400&deg;C. The constant temperature is maintained using HiTec, a molten salt which we have used successfully for many years. Not pictured in Figure 4.1 is a recycling process for HiTec which allows for the salt to be completely recycled, and which produces all the steam used in the process. Additionally, a 1.5 atm pressure drop is assumed along the length of the column to account for the friction inherent in a packed column.
<br>
<br>

## 4.1.3 Separation
The output stream from the reactor is fed directly into a set of three condensers. All three condensers are operating simultaneously, one in each of three modes: desublimation, melting, and standby. The condenser cycles through the three modes as such:
1. During desublimation, a low temperature oil is used to selectively deposit the organic components of the gas stream in solid form on the heat transfer surface. When the heat transfer surface is completely covered by the solid buildup, the gas is rerouted to the condenser on standby.
2. Next, a high temperature oil is used to melt the solid deposit.
3. After melting, the condenser waits on standby until the gas is once more rerouted to it for desublimation.
<br>
CONDENSEX, the supplier of the condensers, assures us that 99% of the organics will be removed from the gaseous stream during desublimation and all of the light gases (nitrogen, water, and carbon dioxide) remain gaseous. The dirty air that includes the remaining 1% of the organics is separated from the liquid organic stream in a vapor/liquid separation vessel, V-701. A level controller manipulates the flowrate of the liquid organic stream (Stream 9) to maintain the liquid level in V-701.
<br>
<br>
The organic stream is heated in E-703, a heat exchanger using medium pressure steam, before being fed to a series of distillation columns. The first column, T-701, separates the lightest component, o-xylene. 5% of the o-xylene rich distillate coming off the top of the column in stream 15 is purged and sent to fired heater H-701 to be combusted as a fuel source, and the rest is recycled. The bottoms product of the first column is cooled using boiler feed water in heat exchanger E-705 before being fed into the second column, T-702. The last column produces our two product streams: <br> <br>
<div align="center">Stream 13 - 20,000 metric tons per year of 95% pure maleic anhydride</div>
<div align="center">Stream 14 - 120,000 metric tons per year of 99% pure phthalic anhydride</div> <br>

## 4.1.4 Recycle and Environmental Control

200,000 tons per year of o-xylene is recycled (Stream 17) instead of being disposed of. The 5% purge is completely combusted in fired heater H-701. The dirty air stream (Stream 8) is treated as a waste stream instead of being released into the environment. <br> <br>
Where possible, heat exchangers were used instead of fired heaters to cut down on fuel costs and emissions (E-701 and E-703). Fired heater H-702 and H-703 were necessary for the operation of the two distillation columns as even high pressure steam was not sufficient to maintain the elevated temperatures required for maintaining the desired column temperatures. 

# 4.2 Manufacturing cost summary
## 4.2.1 Revenue <br>
The yearly revenue was calculated using the flow rates of the product streams in the above process flow diagram, the cost in 2007 of phthalic anhydride and maleic anhydride from Intratec [7], and the CEPCI values from 2007 and 2018 [8]. The total yearly revenue, shown below in Table 4.1, is **$199,000,000**. <br>

**Table 4.1 Cost of Raw Materials and Yearly Revenue from Sales** <br>
![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/Revenue.png)

## 4.2.2 Raw Material Cost <br>

The cost of raw materials was calculated using the flow rate of the o-xylene feed (Figure 4.1, Stream 3), the cost in 2007 of o-xylene from Intratec [7], and the CEPCI values from 2007 and 2018 [8]. There was assumed to be no cost associated with the inlet air stream. The annual cost of raw materials, shown above in Table 4.2.1, is **$120,000,000**.

## 4.2.3 Itemized Utilities <br>

Table 4.2 below displays the itemized duty requirements and utility stream costs involved in calculating yearly itemized utility costs. Cooling duties are displayed as negative numbers in red, while heating duties are displayed as positive numbers in black. Duties for each unit are those simulated by Aspen and scaled by an efficiency for each unit type based on heat exchanger heuristics, except for E-702a/b/c.

__Total Cost of Utilities: $6,000,000/yr__

**Table 4.2 Itemized Utilities for Process Components** <br>

<img width="797" alt="Screen Shot 2020-03-15 at 5 45 04 PM" src="https://user-images.githubusercontent.com/58531398/76714542-cad8bd80-66e4-11ea-981f-7a16536c932c.png"> <br>

 There are several important assumptions to note:
* H-701 is fed the O-xylene released in purge stream 16. The energy produced by combusting O-xylene (4552 kJ/mol) is enough to satisfy H-701 requirements with 90% efficiency, see Appendix A.4. 
* All steam utilities are produced by cooling the HiTec Molten salt used in reactor cooling. For details in calculating the $/GJ for BFW and HiTec cooling streams, see Appendix A.1 and A.2.
* The $/GJ for the cooling utility of the specialized condenser can be estimated as 3 times the cost of cooling water required to meet the same energy requirements. For details in calculating cooling duty required by the specialized condenser (E-702a/b/c) for desublimation and subsequent melting, see Appendix A.3. 
* Fired Heaters operate with a 80% thermal transfer efficiency.
* Heat exchangers operate with a 90% thermal transfer efficiency between utility and process streams.

## 4.2.4 Personnel and Equipment Costs <br>

The calculations for the required number of operators and the associated cost of operating labor are shown in Appendix A.5. The assumptions made in these calculations include 8000 operating hours per year, 3 weeks of vacation per operator per year, and five 8-hour shifts per operator per week. The calculations show that our plant will require **12 operators**. The average operator salary used in our calculations was the 2010 value given by *Turton* [5] scaled by the CEPCI values in 2010 and 2018 [8]. Our annual cost of operating labor is **$780,000**.

The equivalent annual operating costs (EAOC) per unit in the plant are shown below in Table 4.2.4. This calculation assumes that the after-tax internal hurdle rate is 9%, and that each piece of equipment has a lifetime equal to that of the plant (10 years). The yearly operating costs for each piece of equipment are based on the itemized utilities, and their total capital investments from the grassroots costs mentioned in the investment summary (Table 4.3). The EAOC for C-701 includes the cost of the driver, D-701. The calculation is shown in Appendix A.7. <br>

**Table 4.3 Equivalent Annual Operating Costs by Unit** <br>

Name	| EAOC [$/yr]
--- | ---
C-701	| $6,031,000 
E-701	| $40,000 
E-702	| $1,164,000 
E-703	| $41,000 
E-704	| $133,000 
E-705	| $46,000 
E-706	| $35,000 
H-701	| $536,000 
H-702	| $1,287,000 
H-703	| $777,000 
T-701	| $24,000 
T-702	| $18,000 
R-701	| $1,972,000 
V-701	| $103,000 
**Total**	| **$12,207,000** 

# 4.3 Investment Summary <br>

The fixed capital investment, which for our plant is the total grassroots cost, is shown below as **$40,000,000** in Table 4.3. For the triple condenser, Unit E-702 a/b/c, the cost was estimated as 15% of all other capital costs, as prescribed by the problem statement. Similarly, the cost of the reactor, Unit V-701 in this table, was estimated as five times the cost of a vessel of the same size. The costs of all other units were calculated in CAPCOST.

**Table 4.4 - Grassroots Cost Summary** <br>

Name	| Grassroots Cost
--- | ---
C-701	| $14,200,000 
D-701	| $2,410,000 
E-701	| $257,000 
E-702	| $5,230,000 
E-703	| $260,000 
E-704	| $296,000 
E-705	| $167,000 
E-706	| $104,000 
H-701	| $3,440,000 
H-702	| $2,300,000 
H-703	| $2,080,000 
T-701	| $156,000 
T-702	| $113,000 
R-701	| $8,400,000 
V-701	| $658,000 
**Total**	| **$40,067,150** 

# 4.4 Equipment summary <br>

## 4.4.1 Compressors and Drivers
**C-701** <br>
Carbon steel <br>
W = 7120 kW <br>
72% adiabatic efficiency
1 spare <br>

**D-401** <br>
Electric/explosion proof <br>
W = 7120 kW
1 spare <br>

## 4.4.2 Heat Exchangers
**E-701** <br>
Carbon steel <br>
A = 287.7 m2 <br>
Design Pressure = 1/10 barg shell/tube <br>
Boiling in shell, steam condensing in tubes <br>
Floating head <br>
Q = 16,012 MJ/h <br>

**E-702 A/B/C** <br>
Carbon steel <br>
A = 248.7 m2 <br>
Design Pressure = 1/0 barg shell/tube <br>
Process fluid in shell, cooling water in tubes <br>
Floating head <br>
Q = 65,499 MJ/h <br>

**E-703** <br>
Carbon steel <br>
A = 291.8 m2 <br>
Design Pressure = 1/10 barg shell/tube <br>
Process fluid in shell, steam condensing in tubes <br>
Floating head <br>
Q = 10,0082 MJ/h <br>

**E-704** <br>
Carbon steel <br>
A = 190.7 m2 <br>
Design Pressure = 1/0 barg shell/tube <br>
Condensing process fluid in shell, boiling in tubes <br>
Floating head <br>
Q = 12,080 MJ/h <br>

**E-705** <br>
Carbon steel <br>
A = 9.158 m2 <br>
Design Pressure = 1/0 barg shell/tube <br>
Condensing process fluid in shell, boiling in tubes <br>
Floating head <br>
Q = 1,582 MJ/h <br>

**E-706** <br>
Carbon steel <br>
A = 13.81 m2 <br>
Design Pressure = 1/0 barg shell/tube <br>
Process fluid in shell, boiling feed water in tubes <br>
Floating head <br>
Q = 1,995 MJ/h <br>

## 4.4.3 Fired Heaters
**H-701** <br>
Fired heater-refractory-lined, stainless-steel tubes <br>
Design Pressure = 1 barg <br>
Q = 8.5 MW <br>
80% thermal efficiency <br>

**H-702** <br>
Fired heater-refractory-lined, stainless-steel tubes <br>
Design Pressure = 1 barg <br>
Q = 2.4 MW <br>
80% thermal efficiency <br>

**H-703** <br>
Fired heater-refractory-lined, stainless-steel tubes <br>
Design Pressure = 1 barg <br>
Q = 1.2 MW <br>
80% thermal efficiency <br>

## 4.4.4 Reactors
**R-701** <br>
316 stainless steel isothermal fluidized bed <br>
Modeled as a plug flow reactor <br>
Spherical catalyst pellet (0.3 mm) <br>
Particle density = 1600 kg/m3 <br>
Void fraction = 0.5 <br>
V = 125.7 m3<br>
10 m tall, 4 m diameter <br>

## 4.4.5 Towers
**T-701** <br>
Carbon steel <br>
D = 0.9 m <br>
30 sieve trays <br>
Feed on tray 15 <br>
0.55-m tray spacing <br>
Column height = 64.0 ft = 19.5 m <br>

**T-702** <br>
Carbon steel <br>
D = 0.9 m <br>
24 sieve trays <br>
Feed on tray 12 <br>
0.55-m tray spacing <br>
Column height = 53.2 ft = 16.2 m <br>

## 4.4.6 Vessels
**V-701** <br>
Vertical <br>
Carbon steel <br>
L/D = 3 <br>
V = 125.7 m3

# 4.5 Cash Flow Analysis <br>

Figure 4.2 shows a summary of the data inputted into the CAPCOST sheet in order to create the cash flow diagram shown in Figure 4.3. The cash flow breakdown for each year is shown in Table 4.5. The full CAPCOST file can be viewed [here](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/CAPCOST_2012_Design_Project_CFD2.xls).

<br>

The assumptions and sources for each specification are as following: 
- Revenue from sales (Section 4.2.1)
- Raw material costs (Section 4.2.2)
- Utility costs (Section 4.2.3)
- Cost of waste treatment (Appendix A.6)
- Cost of operating labor (Section 4.2.4)
- FCIL (Grassroots cost from Section 4.3)
- The taxation (35%) and annual interest (9%) rates given by the problem statement
- Using default functions of other inputs for salvage value and working capital
- Assuming the default cost of $1.25 million for land

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/COMsummary.png)
<br>

<div align="center"><b>Figure 4.2:</b> Cost Component Summary</div> <br>
<br>

![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/CFD.png)
<div align="center"><b>Figure 4.3:</b> Cash Flow Diagram</div> <br>
<br>

**Table 4.5: Cash Flow Summary by year** <br>
![](https://github.com/WylieFKau/Wi2020_CHEME485_FinalProject/blob/master/FR_components/CashFlowSummary.png)
<br> <br>
The cash flow diagram in Figure 4.3 gives the cumulative discounted cash flow on the y-axis and how many years have passed on the x-axis. The cash flow becomes positive by the end of year three, meaning we have offset the initial investment. The net present value of the plant at the end of the 10-year plant life is **$108 million**, as shown in Table 4.5.