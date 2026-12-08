<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,100:ff0084&height=180&section=header&text=UGAST%2A%20Rescue%20Planner&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Urgency-Guided%20Adaptive%20Sampling%20Tree&descAlignY=58" alt="UGAST* Rescue Planner" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**[🚀 Live demo](https://nirban-roy.github.io/UGAST-Rescue-Planner/)**

</div>

An interactive simulation of a drone finding rescue paths through obstacles, running entirely in the browser.

## ✨ Features

| | |
|---|---|
| 🌳 **Adaptive tree growth** | Samples the space intelligently |
| 🚑 **Urgency first** | Prioritises urgent targets |
| 🧲 **Potential fields** | Forces steer away from hazards |
| 🔁 **Live re-routing** | Replans when asked |
| 🗺️ **New terrain** | Generate, pause and reset at will |

## 🔄 How it works

```mermaid
flowchart LR
    A(["Terrain"]):::input --> B["Grow tree"]:::process
    B --> C["Urgency + forces"]:::process
    C --> D[/"Best path"/]:::output
    D -. re-route .-> B
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
git clone https://github.com/Nirban-Roy/UGAST-Rescue-Planner.git
```

Then open `index.html` in a web browser.

## 🗂️ Directory structure

```text
UGAST-Rescue-Planner/
└── index.html
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
