# 📊 Generate Yearly Report - Dispatcher (Windows)

![UiPath](https://img.shields.io/badge/UiPath-REFramework-FA4616?style=for-the-badge&logo=uipath&logoColor=white)
![NET Framework](https://img.shields.io/badge/.NET_6-Windows-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

Componenta **Dispatcher** din ciclul de procesare automatizată a rapoartelor anuale (*Yearly Report Generation*). Proiectul este construit pe baza **Robotic Enterprise Framework (REFramework)** pentru arhitectura modernă Windows (.NET 6).

## 🚀 Ce face proiectul?

* **Autentificare securizată:** Conectare automată în platforma ACME System 1 folosind credentiale din Orchestrator.
* **Extragere & Filtrare Date:** Navighează la secțiunea Work Items, extrage datele tabulare și aplică reguli de business (ex. filtrarea elementelor de tip `WI4` active).
* **Încărcare în Queue:** Trimite itemii validați direct în UiPath Orchestrator Queue pentru a fi procesați ulterior de modulul Performer.

## 📁 Structura proiectului

```text
Generate_Yearly_Report_Dispatcher_Windows/
├── Data/
│   └── Config.xlsx                     # Setări de mediu, Assets și Queue Name
├── Framework/                          # Modulele standard REFramework
├── System1/                            # Workflow-uri specifice ACME System 1
│   ├── System1_Login.xaml              # Autentificare securizată
│   ├── System1_NavigateTo_WI.xaml      # Navigare la Work Items
│   ├── System1_ScrapeDataTable.xaml    # Extragerea tabelului de date
│   ├── System1_FilterWIDataTable.xaml  # Filtrarea itemilor de tip WI4
│   └── System1_Close.xaml              # Închiderea sesiunii web
├── Main.xaml                           # Orchestratorul principal
├── PopulateQueue.xaml                  # Adăugarea datelor filtrate în Orchestrator
└── project.json                        # Dependențe și configurație
