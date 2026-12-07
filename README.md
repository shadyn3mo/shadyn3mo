<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=Zihan%20Zhang&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=Ph.D.%20%7C%20Emerging%20Memory%20Systems%20%7C%20Physics-Informed%20ML&descSize=16&descAlignY=52" width="100%"/>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=800&color=6366F1&center=true&vCenter=true&width=600&lines=Workload-Aware+Memory+Co-Design;Physics-Informed+Machine+Learning;From+Device+Models+to+Architectures" alt="Typing SVG" />

<p>
  <a href="https://shadyn3mo.github.io">
    <img src="https://img.shields.io/badge/Website-shadyn3mo.github.io-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/>
  </a>
  <a href="https://scholar.google.com/citations?hl=en&user=cD5NZnQAAAAJ">
    <img src="https://img.shields.io/badge/Google%20Scholar-Papers-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar"/>
  </a>
  <a href="mailto:zihanz@outlook.com">
    <img src="https://img.shields.io/badge/Email-Contact-6366F1?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://linkedin.com/in/zihanz">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/shadyn3mo">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

📍 Gresham, OR &nbsp;&nbsp;·&nbsp;&nbsp; <img src="https://komarev.com/ghpvc/?username=shadyn3mo&label=Visitors&color=6366F1&style=flat-square" alt="Profile views" />

</div>

---

## 🌟 About Me

Ph.D. in ECE from **Tufts University** (2026). My dissertation, *Workload-Aware Co-Design for Emerging Memory Systems: From Device Models to Architectures*, asks when a computing system can use denser memories such as RRAM and gain-cell eDRAM and still meet the lifetime, accuracy, and deadlines of its application. The endurance and retention limits of these memories constrain a design only where the workload exercises them, so I derive requirements from how a workload uses its memory and compare designs as complete caches and accelerators.

Most recently an **ML Research Intern at onsemi** (Summer 2026), modeling ReRAM switching and resistance distributions. At Tufts I led **msxFI**, the DNN reliability pipeline of the NSF-funded MemSysExplorer framework.

**Research Focus:** `Emerging Memory Systems` `Design-Space Exploration` `Memory Reliability` `Physics-Informed ML` `RRAM & Gain-Cell eDRAM`

---

## 🛠️ Technical Skills

<table>
<tr>
  <td valign="top">
    <h3>Modeling & EDA</h3>
    <ul>
      <li>Sentaurus TCAD</li>
      <li>Cadence Virtuoso</li>
      <li>Synopsys Custom Compiler</li>
      <li>HSPICE / Verilog-A</li>
      <li>NVSim</li>
    </ul>
  </td>
  <td valign="top">
    <h3>Programming & ML</h3>
    <div align="center">
      <img src="https://skillicons.dev/icons?i=python,pytorch,cpp,docker" />
    </div>
    <ul>
      <li>Python (PyTorch, NumPy, pandas)</li>
      <li>C / C++</li>
      <li>Docker / Linux / HPC</li>
    </ul>
  </td>
  <td valign="top">
    <h3>Research Domains</h3>
    <ul>
      <li>Semiconductor Physics</li>
      <li>NVM (ReRAM/FeFET)</li>
      <li>Compute-in-Memory</li>
      <li>Generative & Probabilistic Models</li>
      <li>Reliability Analysis</li>
    </ul>
  </td>
</tr>
</table>

---

## 📝 Featured Work

### PIGen: Accelerating ReRAM Co-Design via Generative Physics-Informed Modeling
[![Paper](https://img.shields.io/badge/Paper-ICCAD%202025-blue?style=for-the-badge)](https://ieeexplore.ieee.org/document/11240964)
[![GitHub](https://img.shields.io/badge/GitHub-PIGen-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TuftsECS/pigen)
*First Author @ IEEE/ACM ICCAD 2025*

> 🚀 **Up to 93× Faster Inference than SPICE** &nbsp;|&nbsp; 🎯 **96.33% Switching-Period Accuracy from 9% of the Training Set**

A physics-informed generative framework for ReRAM device-circuit co-design: a PINN handles forward prediction of device behavior, and a CVAE handles inverse design of operating parameters from target specifications.

### PIGen-X: Closed-Loop Co-Design of RRAM Devices and Last-Level Caches with Physics-Guided Current Prediction
![Journal](https://img.shields.io/badge/IEEE%20TCAD-Under%20Review-blue?style=for-the-badge)
*First Author @ IEEE TCAD (journal extension of PIGen)*

> ⚡ **56% to 59% Lower LLC Trace Energy** vs. equal-capacity SRAM &nbsp;|&nbsp; ✅ **0 of 120** selected designs missed their endurance requirement

Extends PIGen to RRAM devices that switch differently: one predictor adapts a physics-based switching model to each device and learns a correction to its current. A closed loop from device to array to workload derives each cache line's endurance requirement from its writes over a service life and ranks complete last-level caches.

### Towards Energy-Efficient and Reliable Embedded DRAM via Application-Aware Optimizations
![Paper](https://img.shields.io/badge/Paper-ICCAD%202026-blue?style=for-the-badge)
*Co-First Author @ IEEE/ACM ICCAD 2026*

> ⚡ **64.6% Lower Inference LLC Energy** vs. FP32 uniform refresh &nbsp;|&nbsp; **81.6%** with INT8

MRB, a refresh policy for eDRAM last-level caches that keeps a few weak cells from setting the refresh rate of the whole cache: it raises the write-wordline voltage swing only on rarely written subarrays and relaxes the bit-error target for fault-tolerant DNN data.

### Event-Driven XR Task Partitioning on Heterogeneous Memory Fabrics
![Paper](https://img.shields.io/badge/Paper-ICCD%202026-blue?style=for-the-badge)
*First Author @ IEEE ICCD 2026*

> ⚡ **92.0% Lower Energy** &nbsp;|&nbsp; ⏱️ **73.3% Lower Latency** (keyword detection, averaged across layers, ReRAM PIM vs. SRAM)

An architecture exploration framework for event-driven XR DNN workloads, comparing SRAM, hybrid SRAM/ReRAM scratchpads, and dedicated ReRAM processing-in-memory (PIM). Combines NVMExplorer, NeuroSim, and XRBench to evaluate task partitioning under energy and latency constraints.

### MemSysExplorer (MSX): A Framework for Next-Gen Memory Systems
[![GitHub](https://img.shields.io/badge/GitHub-MemSysExplorer-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TuftsECS/MemSysExplorer)
*Collaborative Research @ NSF CIRC Program*

I led **msxFI**, the bit-level fault-injection pipeline that models multi-level cell errors in ReRAM/FeFET and leakage-induced bit flips in eDRAM/DRAM to measure DNN accuracy loss. As a member of the tech team in a ~20-person collaboration across Tufts, Harvard, and Amherst College, I also added advanced-node eDRAM and DRAM support to the simulation backend.

---

## 💡 Side Project

### Bobi: AI-Powered Smart Food Inventory App

An iOS app I built to solve everyday food management challenges—voice/receipt input, AI recipe suggestions, and expiration tracking to reduce waste. A fun example of applying AI to real-world problems.

---

<div align="center">

### Let's Collaborate

I'm always open to discussing new ideas in memory tech, AI hardware, or other exciting research areas. Feel free to reach out!

<br>

<a href="https://github.com/shadyn3mo?tab=repositories"><img alt="All Repositories" title="All Repositories" src="https://custom-icon-badges.demolab.com/badge/-Click%20Here%20For%20All%20My%20Repos-6366F1?style=for-the-badge&logoColor=white&logo=repo"/></a>

<br>
<br>

**Thanks for visiting!**

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./images/github-snake.svg" />
  <img alt="github-snake" src="./images/github-snake.svg" style="width: 100%;" />
</picture>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>
