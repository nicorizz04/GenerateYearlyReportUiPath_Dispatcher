# Generate Yearly Report - Dispatcher (Windows)

## Overview
This repository contains the **Dispatcher** component of the automated Yearly Report Generation processing cycle. Built on top of the enterprise-grade **Robotic Enterprise Framework (REFramework)** and configured for the modern Windows target framework (.NET 6), this project specializes in extracting work items from the source application and securely staging them into an Orchestrator Queue.

The Dispatcher handles safe authentication, parses systemic datatables from the application layers, applies custom business rules to isolate required work item types (e.g., filtering for active `WI4` tokens), and uploads transaction items in bulk to drive the high-volume downstream execution loop.

---

## Project Structure
The repository layout isolates setup parameters, systemic configurations, and specific target integration layers:

```text
Generate_Yearly_Report_Dispatcher_Windows/
├── .entities/
├── .local/
│   └── AllDependencies.json        # Restores execution library bindings
├── Data/
│   ├── Config.xlsx                 # Environment Assets, Constants, and Queues
│   ├── Input/
│   ├── Output/
│   └── Temp/
├── Documentation/
│   └── REFramework Documentation-EN.pdf
├── Framework/                      # Base REFramework State Machine modules
├── System1/                        # Core ACME System 1 application workflows
│   ├── System1_Close.xaml          # Gracefully terminates web session
│   ├── System1_FilterWIDataTable.xaml # Isolates targeted transaction items
│   ├── System1_Login.xaml          # Secure credential authentication
│   ├── System1_NavigateTo_WI.xaml  # System dashboard routing logic
│   └── System1_ScrapeDataTable.xaml # Tabular data extraction rules
├── Main.xaml                       # Master Automation Entry Point
├── PopulateQueue.xaml              # Enqueues filtered work transaction arrays
└── project.json                    # Target dependencies & runtime manifest
```

---

## REFramework State Management
As a specialized Dispatcher, the framework operates linearly to complete bulk ingestion across data matrices without transaction-level looping:
1. **Initialization:** Parses `Config.xlsx`, retrieves secure credential assets, and initializes web sessions in ACME System 1.
2. **Get Transaction Data:** Evaluates if the primary data board or page matrices have already been processed to prevent duplicates.
3. **Process Transaction:** Routes to the Work Items table, scrapes data fields, applies custom filters, and bulk-inserts individual data models directly into Orchestrator.
4. **End Process:** Closes open browser sessions cleanly, wipes memory buffers, and exits.

---

## Environment Matrix (`Data/Config.xlsx`)
Key external parameters configured within the assets layer:
* **logF_BusinessProcessName:** `Generate_Yearly_Report_Dispatcher`
* **OrchestratorQueueName:** `YearlyReport_Performer_Queue`
* **ACME_Url:** `https://acme-test.uipath.com/`
* **ACME_Credential:** `ACME_User_Credentials`

---

## Quick Start & Deployment
1. Ensure an Orchestrator Queue named `YearlyReport_Performer_Queue` is configured in your tenant.
2. Clone the directory:
   ```bash
   git clone https://github.com/NicoriciIoan/Generate_Yearly_Report_Dispatcher_Windows.git
   ```
3. Open `Main.xaml` in UiPath Studio (Version 2023.4+).
4. Run a NuGet package restore to load required dependencies, and execute.

---

## Project Credits
* **Developer:** Nicorici Ioan
* **Engineering Profile:** Applied Electronics, Faculty of Electronics, Telecommunications and Information Technology, National University of Science and Technology Politehnica Bucharest.
