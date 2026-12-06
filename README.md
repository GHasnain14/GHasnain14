<div align="center">

# Hi, I'm Ghulam Hasnain

<a href="https://sites.google.com/view/ghulam-hasnain/home">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3500&pause=900&color=2F80ED&center=true&vCenter=true&width=640&lines=Mechatronics+and+Control+Engineer;Safety+and+control+systems+for+energy+infrastructure;Learning-based+control+that+stays+safe;Computer+vision+for+robots+and+machines" alt="Typing intro" />
</a>

[![Portfolio](https://img.shields.io/badge/Portfolio-website-2F80ED?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sites.google.com/view/ghulam-hasnain/home)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ghulamhasnain14-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ghulamhasnain14/)
[![Email](https://img.shields.io/badge/Email-get_in_touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ghulamhasnain172@gmail.com)

</div>

I build safety and basic process control systems for oil and gas at INTECH Process Automation: PLC-based wellhead control panels, PSD/ESD shutdown logic and DNP3 telemetry for sites in Saudi Arabia, the UAE and Iraq. B.Sc. in Mechatronics and Control Engineering from UET Lahore (2024).

On my own time I work on the question that industry made me care about: **how can a controller learn from data and still be trusted in places where a failure is dangerous?** I'm applying for an MSc, with a PhD in mind.

## Projects

| | Project | Result |
|:-:|---|---|
| <a href="https://github.com/GHasnain14/Safe-microgrid-control"><img src="https://raw.githubusercontent.com/GHasnain14/Safe-microgrid-control/main/results/figures/2_safety_filter.png" width="230"></a> | **[Safe microgrid control](https://github.com/GHasnain14/Safe-microgrid-control)**<br>MPC and a learned controller run a solar and battery system for a year of real data. An independent safety filter guards the learned one. | MPC cuts electricity cost by **16.5%**.<br>Safety breaches: **661 hours → 0**, for +0.2% cost. |
| <a href="https://github.com/GHasnain14/precision-weed-spraying"><img src="https://raw.githubusercontent.com/GHasnain14/precision-weed-spraying/main/results/spray_tradeoff.png" width="230"></a> | **[Precision weed spraying](https://github.com/GHasnain14/precision-weed-spraying)**<br>A camera model finds weeds in 17,509 field photos; a decision layer turns that into nozzle commands. | **97.2%** test accuracy.<br>About **10%** of blanket herbicide at 10% weed cover. |
| <a href="https://github.com/GHasnain14/maze-search-algorithms"><img src="https://raw.githubusercontent.com/GHasnain14/maze-search-algorithms/main/results/figures/1_nodes_vs_ucs.png" width="230"></a> | **[Path planning in mazes](https://github.com/GHasnain14/maze-search-algorithms)**<br>A*, UCS, Dijkstra and iterative deepening on mazes up to 500×500. I found and fixed bugs in my own 2024 course code. | A* explores **17 to 40%** fewer nodes than UCS in mazes with loops. |
| | **[LSTM anomaly detection](https://github.com/GHasnain14/Anomaly-Detection-in-Industrial-Time-Series-Data-using-LSTM-Gas-metering-skid-)**<br>An LSTM autoencoder flags abnormal flow, pressure and temperature on a gas metering skid. | Industrial proof of concept; public version uses synthetic data. |

<details>
<summary><b>Click for more on each project</b></summary>
<br>

**Safe microgrid control.** One year of hourly data from a school building (300 kWp PV, 500 kWh battery, time-of-use tariff). I compared rule-based control, model predictive control re-solved every hour, a carbon-aware version and a neural network that imitates MPC. On its own the network left the safe 10 to 90% battery window in 661 of 2,928 test hours. The safety filter sits beside it like a safety PLC beside a process PLC, and brought that to zero; a property test checked it on 100,000 random cases. *Python, cvxpy, HiGHS, scikit-learn.*

<img src="https://raw.githubusercontent.com/GHasnain14/Safe-microgrid-control/main/results/figures/1_week_grid_and_soc.png" width="700">

**Precision weed spraying.** MobileNetV3 fine-tuned on DeepWeeds with the authors' official split. The spray threshold is chosen on validation data and only then tested: 95.5% of weeds sprayed and 0.7% of clean ground. One image takes 32.5 ms on two CPU threads. It follows on from my B.Sc. thesis, a vision-guided spray-painting robot with under 5 mm accuracy. *PyTorch, Google Colab.*

<img src="https://raw.githubusercontent.com/GHasnain14/precision-weed-spraying/main/results/confusion_matrix.png" width="500">

**Path planning.** Randomised depth-first maze generator plus five search algorithms. In 2026 I went back to my course code, found a mistyped Euclidean heuristic and inconsistent node counts, added tests and re-ran a fair benchmark. *Python, pytest.*

</details>

## How the pieces connect

```mermaid
flowchart LR
    A["Industry<br/>safety PLCs, PSD/ESD,<br/>DNP3 telemetry"] --> B["Safe microgrid control<br/>learned controller +<br/>safety filter"]
    C["B.Sc. thesis<br/>vision-guided<br/>spray robot"] --> D["Precision weed spraying<br/>vision + spray decisions"]
    B --> E(["Goal: robots and controllers<br/>that learn and stay safe"])
    D --> E
```

## Tools I use

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,cpp,matlab,git,linux&theme=light" alt="Tools">
</p>

Siemens S7-400 Safety · Honeywell Safety Manager SC · Modbus TCP/IP · DNP3 · Simulink Multibody · SolidWorks
