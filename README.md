<div align="center">

# WatDet - Smart Water Quality Monitoring

### Monitor water quality • Flag unsafe readings • Guide alerts and purification

**K! Hacks 4.0 · Clean and Safe Drinking Water · Team Rapid Prototype**

<a href="https://agent-6b09b160f28c03df--graceful-kangaroo-cd8083.netlify.app/"><img src="https://img.shields.io/badge/OPEN%20PROTOTYPE-LIVE-2563EB?style=for-the-badge&amp;logo=rocket&amp;logoColor=white" alt="Open the WatDet prototype" height="44"></a>

<a href="WhatsApp%20Image%202026-11-28%20at%208.49.30%20PM.jpeg"><img src="WhatsApp%20Image%202026-11-28%20at%208.49.30%20PM.jpeg" alt="WatDet prototype with water testing, filtration, and mobile status display" width="760"></a>

</div>

---

## 💧 Overview

Water quality can change between its source and point of use. WatDet is a prototype concept for monitoring water-quality readings, notifying users when readings fall outside configured limits, and supporting a response that can include isolation, purification, and follow-up testing.

The concept combines water-quality sensors, an ESP32 or Arduino controller, cloud data handling, an app experience, and a filtration setup. It is intended to support awareness and response, not replace certified water testing or public-health guidance.

> **Important:** Sensor readings are screening indicators, not proof that water is safe to drink or identification of a specific contaminant. Use qualified laboratory testing and local public-health advice to confirm drinking-water safety.

## ✨ Project Details

| Item | Details |
|---|---|
| Project | WatDet - Water Contamination Detection and Purification System |
| Team | Rapid Prototype |
| Institution | Bannari Amman Institute of Technology |
| Event | K! Hacks 4.0 |
| Problem track | To Assure Clean and Safe Drinking Water |
| Live prototype | [Open WatDet](https://agent-6b09b160f28c03df--graceful-kangaroo-cd8083.netlify.app/) |

## 🚀 What the Prototype Explores

| Capability | Concept |
|---|---|
| Water-quality monitoring | Read pH, TDS, turbidity, and temperature sensors |
| Local processing | Collect sensor readings with an ESP32 or Arduino controller |
| Quality assessment | Compare readings with configured ranges and flag results for review |
| User notifications | Show a water-quality status and surface an unsafe-reading warning |
| Purification workflow | Isolate the supply, use suitable filtration, and test again |
| Reporting | Let users report a concern and route it for follow-up |
| Data and analysis | Explore cloud storage and AI/ML-assisted analysis of readings |

The presentation describes cloud services, AI/ML analysis, and voice notifications as part of the proposed system. Their availability and performance should be verified in the live prototype before treating them as implemented features.

## 🖼️ Project Gallery

*Images below are project reference and concept visuals.*

<table>
  <tr>
    <td align="center"><img src="WhatsApp%20Image%202026-11-28%20at%208.49.30%20PM.jpeg" alt="WatDet hardware and app prototype" width="380"><br><strong>Prototype concept</strong></td>
    <td align="center"><img src="WhatsApp%20Image%202026-11-28%20at%208.52.10%20PM.jpeg" alt="Sensors, controller, filters, pump, app, and alerts" width="380"><br><strong>Devices and components</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="WhatsApp%20Image%202026-11-28%20at%208.54.44%20PM.jpeg" alt="Software tools proposed for WatDet" width="380"><br><strong>Software tools</strong></td>
    <td align="center"><img src="WhatsApp%20Image%202026-11-28%20at%208.56.08%20PM.jpeg" alt="Water sampling, analysis, alerts, and remediation workflow" width="380"><br><strong>Application workflow</strong></td>
  </tr>
</table>

---

## ⚙️ System Workflow

```mermaid
flowchart TD
    A([START]) --> B[Water Source]
    B --> C[Water Collection Tank]
    C --> D[Initial Water Quality Testing]
    D --> E[Water Quality Sensors]
    E --> E1[pH Sensor]
    E --> E2[TDS Sensor]
    E --> E3[Turbidity Sensor]
    E --> E4[Temperature Sensor]
    E1 --> F[ESP32 / Arduino Controller]
    E2 --> F
    E3 --> F
    E4 --> F
    F --> G[Send Data to Cloud Database]
    G --> H[AI Based Water Quality Analysis]
    H --> I{Is Water Quality Acceptable?}

    I -->|YES| J[Display Safe Range Readings]
    J --> K[Send Results to WatDet App]
    K --> L[Continuous Monitoring]

    I -->|NO| M[Identify Contamination Warning]
    M --> N[Stop / Isolate Water Supply]
    N --> O[Send Alert to User]
    O --> P[AI Voice Call Notification]
    P --> Q[Activate Suitable Filtration Process]
    Q --> R[Filtration and Purification]
    R --> S[Post-Filtration Sensor Testing]
    S --> T{Quality Improved?}

    T -->|YES| U[Further Safety Verification]
    U --> V[Release Only After Verification]
    V --> K

    T -->|NO| W[Keep Water Isolated]
    W --> X[Maintenance / Expert Inspection]
    X --> Q

    K --> Y{Complaint Required?}
    O --> Y
    Y -->|YES| Z[User Submits Complaint]
    Z --> AA[Send Complaint to Concerned Authority]
    AA --> AB[Authority Receives Complaint]
    AB --> AC[Inspection and Corrective Action]
    AC --> AD[Update Complaint Status]
    AD --> AE[Notify User Through App]
    AE --> AF([COMPLAINT CLOSED])

    Y -->|NO| L
    L --> D
```

### Workflow at a glance

| Stage | Input | Processing | Intended outcome |
|---|---|---|---|
| 1. Sample | Water from a source | Collect in a tank | Sample ready for measurement |
| 2. Measure | Water sample | Read pH, TDS, turbidity, and temperature | Sensor readings |
| 3. Assess | Sensor readings | Compare readings with configured ranges | Status for review |
| 4. Notify | Out-of-range reading | Display warning and send an alert | User informed |
| 5. Treat | Isolated water | Apply an appropriate filtration process | Treated sample |
| 6. Retest | Treated sample | Measure quality again and verify | Decision on next steps |
| 7. Follow up | User complaint or flagged result | Route for inspection and record status | Follow-up tracked |

---

## 🧰 Hardware Components

| Component | Purpose in the concept |
|---|---|
| pH sensor | Measures the sample's pH |
| TDS sensor | Estimates total dissolved solids |
| Turbidity sensor | Indicates cloudiness from suspended particles |
| Temperature sensor | Measures water temperature |
| ESP32 / Arduino | Reads sensors and coordinates local processing |
| Sediment filter | Captures larger suspended particles |
| Activated carbon filter | Supports reduction of some taste, odor, and organic compounds |
| RO membrane | Provides a membrane filtration stage |
| UV sterilizer | Provides a UV treatment stage when correctly designed and operated |
| Water pump | Moves water through the prototype setup |

*Actual treatment effectiveness depends on component specifications, water conditions, installation, and maintenance. Filtration does not guarantee potability.*

## 🧑‍💻 Software and Tools

The presentation identifies these tools for the proposed system; this table does not imply that every integration is active in the deployed demo.

| Tool / service | Intended role |
|---|---|
| Arduino IDE | Program the controller and read sensor values |
| Python | Explore data analysis and AI/ML models |
| Firebase | Store readings, reports, and complaints |
| VS Code | Develop application, backend, and web services |
| Figma | Design the application interface |
| WatDet app | Present readings, status, alerts, and reporting options |

## 🔔 Decision and Response

1. Read the sample using the configured sensors.
2. Compare readings to the project's selected reference ranges.
3. If readings are within range, show the measured values and continue monitoring.
4. If readings are outside range, warn the user and keep the water isolated pending review.
5. If filtration is used, test the treated sample again and verify before any release decision.
6. Record reports and route concerns for appropriate follow-up.

Thresholds should be selected from relevant drinking-water guidance and validated for the specific sensors and conditions. Avoid interpreting a single sensor reading as proof that water is safe or unsafe.

## 📚 References

1. [Research article (PII: S2405844024167771)](https://linkinghub.elsevier.com/retrieve/pii/S2405844024167771)
2. [Water, 14(22), 3621](https://www.mdpi.com/2073-4441/14/22/3621)
3. [Research article (PII: S2405844024039513)](https://linkinghub.elsevier.com/retrieve/pii/S2405844024039513)
4. [Sensors, 25(6), 1918](https://www.mdpi.com/1424-8220/25/6/1918)

## 👥 Team

**Rapid Prototype** · **Bannari Amman Institute of Technology**

| Name | Role | Department | Year |
|---|---|---|---|
| Saran A | Leader | CSE | 1 |
| Vasanthabalan M I | Circuit Developer | EEE | 1 |
| Sethuraman J L | Programmer | CSE | 1 |
| Santhosh Kumar | Programmer | CSE | 1 |

---

<div align="center">

**Measure carefully. Flag concerns early. Verify before use.**

</div>
