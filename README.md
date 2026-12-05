# Roentgen Labs

**Medical physics, written in code.**

In 1895 Wilhelm Röntgen made the invisible visible. Roentgen Labs builds software for the people who now shape that radiation into treatment: tools that automate radiotherapy planning, measure plan quality, and catch problems before they reach a patient.

## What I work on

- **Eclipse scripting (ESAPI):** plug-ins that take the repetitive, error-prone steps out of treatment planning
- **VMAT auto-planning:** rule-driven planning for breast, plus TBI, CSI and TMLI workflows
- **Plan quality analytics:** complexity metrics and pre-flight checks that put a number on how deliverable a plan is
- **AI in the clinic:** offline models that run on the planning workstation, with a human reviewing every result
- **Python automation:** drivers and pipelines that connect planning systems, DICOM files and data

## Projects

| Project | What it does | Built with |
|---|---|---|
| VMAT Plan Helper | Automates VMAT plan setup in Eclipse: body correction, couch, planning structures, isocentre and arcs | C#, ESAPI |
| Breast VMAT Planner | Breast VMAT planning with arc geometry, measured objective sets, clinical goals and pre-flight checks | C#, ESAPI |
| VMAT Flash Tool | Adds and checks skin flash on VMAT plans | C#, ESAPI, Python |
| Plan Complexity Index | More than 20 complexity metrics from the literature (MCS, SAS, edge metric, leaf travel and more) combined into one 0–1 index; runs inside Eclipse or on DICOM RT Plan files | C#, ESAPI, DICOM |
| Wire & Contrast Auto-Contouring | Finds radiopaque wires, markers and contrast on planning CT and creates Eclipse structures, fully offline | Python, AI, ESAPI |
| Talos Driver | Runs RapidPlan auto-planning from a patient ID: prepares, validates, queues and follows each run | Python |
| TBI / CSI / TMLI Auto-Planning | Adapting an open-source total-body and craniospinal auto-planner for local use | C#, ESAPI |
| [RSO-MRF Tracker](https://github.com/Roentgen-Labs/RSOMRFTracker) | Android study planner for the AERB RSO-MRF exam | Android |

## Toolbox

C# · .NET · Eclipse Scripting API · Python · DICOM · machine learning · Android

---

<sub>Research and personal projects. Not cleared for clinical use: validate in your own clinic before relying on any result. Not affiliated with Varian or AERB.</sub>
