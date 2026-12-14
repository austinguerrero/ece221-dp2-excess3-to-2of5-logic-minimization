# Logic Minimization: Excess-3 to 2-of-5 Code Converter
**ECE 221 Digital Logic Design · Design Project 2 · Valparaiso University · Fall 2026**

> **Key result:** 19 gates on 5 ICs (minimum-IC design) vs. 22 gates on 7 ICs (minimum-gate design)

Designed the same code converter twice, once for the fewest gates and once for the fewest ICs, to show why the two goals give different answers.

## What I did

- Minimized five output functions in Minilog in SOP and POS form, in single- and multiple-output mode.
- Minimum-gate design: 22 AND, OR, and NOT gates, which still needs seven ICs.
- Minimum-IC design: 19 gates on five ICs, using don't-care inputs and four XOR gates to share logic between outputs.
- Built both in OrCAD Capture and verified the correct 2-of-5 code for all ten valid inputs in PSpice.

## Report
- [Full report (PDF)](Guerrero_ECE221_DP2_Logic_Minimization_Code_Converter.pdf)
- Revised December 2026; corrections are listed in the report’s Revision Notes.

## Figures

### Schematic: Minimum-IC design: 19 gates on five ICs
![Minimum-IC design: 19 gates on five ICs](DP2_Minimum_IC_Schematic.jpg)

### Schematic: Minimum-gate design: 22 AND/OR/NOT gates
![Minimum-gate design: 22 AND/OR/NOT gates](DP2_Minimum_Gate_Schematic.jpg)

### Waveform: PSpice simulation of the minimum-IC design
![PSpice simulation of the minimum-IC design](DP2_Minimum_IC_Waveform.jpg)

### Waveform: PSpice simulation of the minimum-gate design
![PSpice simulation of the minimum-gate design](DP2_Minimum_Gate_Waveform.jpg)

## Tools
Minilog, Karnaugh maps, OrCAD Capture, PSpice

---

**Austin Guerrero** · Electrical Engineering, Valparaiso University (Christ Honors College)  
Portfolio: [austinguerrero.dev](https://austinguerrero.dev) · LinkedIn: [in/guerrero-austin](https://www.linkedin.com/in/guerrero-austin)
