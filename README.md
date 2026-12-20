# AeroFlow Intelligence

**Jayanand Mathad, PMP® · Independent aviation repair scheduling study**

Which component should a repair shop work on next when several orders compete for qualified technicians?

## Explore the results

Use the GitHub Pages link under **About** if available. To explore offline, choose **Code → Download ZIP**, extract the folder and open **index.html** in a browser. No installation is required to view the dashboard.

Start with **Study results**. Compare first in, first out with the likely-route policy under normal staffing using reviewed records. Across 2,000 simulated orders, on-time dispatch rose from 20.2% to 44.3%. Total overdue days fell by 22.5%. The trade-off matters. 41 orders moved from on time to late.

The browser shows saved results. The other dashboard tabs demonstrate a separate pilot. Neither represents operational performance at a real repair station.

## Files

- [Research paper](AeroFlow_Research_Study.pdf) · Method, assumptions, sources and limitations
- [Research archive](AeroFlow_Research.zip) · Python source, synthetic data, saved runs, validation checks and documentation
- AeroFlow_Intelligence.html · Interactive dashboard
- AeroFlow_Findings.html · Summary of findings

## Reproduce the analysis

Extract the inner research archive into a fresh folder. Follow README.txt inside it for dependencies and commands. Start with analyse.py to work from saved runs. Running experiment.py replaces the archived runs in the working folder. Solver versions and time limits may affect results.

Jayanand Mathad defined the operational problem and clarified repair timing rules. AI tools contributed to the design, code, analysis, illustrations and writing. The study draws on [Schumann et al. (2026)](https://ceur-ws.org/Vol-4285/paper-03.pdf). See the paper for figure credits. Independent validation is pending.
