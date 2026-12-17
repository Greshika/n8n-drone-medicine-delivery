# Medicine Delivery by Drone: n8n AI Agent Workflow

An agentic AI workflow built in **n8n** that plans safe medicine deliveries by drone to remote villages. It checks whether the location is allowed, selects the best drone type, has a second reviewer check the plan, retries if the plan is unsafe, remembers past deliveries, and asks a human manager for approval on high-risk deliveries.
A second workflow monitors the drone's battery during flight and reacts if the charge runs low or is fully drained.

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Features](#features)
3. [Architecture](#architecture)
4. [Workflow Steps](#workflow-steps)
5. [Drone Fleet and Selection Rules](#drone-fleet-and-selection-rules)
6. [Battery Logic](#battery-logic)
7. [Fully Drained Battery Handling](#fully-drained-battery-handling)
8. [In-Flight Battery Monitor](#in-flight-battery-monitor)
9. [Tech Stack](#tech-stack)
10. [Setup](#setup)
11. [Running and Testing](#running-and-testing)
12. [Sample Input and Output](#sample-input-and-output)
13. [Repository Structure](#repository-structure)
14. [Security Notes](#security-notes)
15. [Limitations and Future Work](#limitations-and-future-work)
16. [Author](#author)


## Problem Statement
A village needs medicine. As the manager of a drone delivery company, you follow these steps before sending a drone:

1. **Webhook:** a customer sends a delivery request, which starts the process.
2. **Guardrail:** check whether the delivery location is allowed. If not, stop.
3. **ReAct Agent (Planner):** check distance, weather and available drones, then select the best drone.
4. **Critic (Reflection):** a second reviewer checks that the drone and plan are safe.
5. **Loop:** if the plan is unsafe, the planner corrects it and sends it for checking again.
6. **Memory and Human Approval:** remember past deliveries to the village, and ask a human manager to approve high-risk deliveries before takeoff.

Additional requirements solved in this project:

- The **type of drone** is chosen by the system and shown in the final output.
- The system handles a drone whose **battery is fully drained**, both before takeoff and during flight.

## Features
- Location guardrail that blocks unapproved villages
- AI planner agent with weather and drone-fleet tools
- Three drone types selected by load, wind and battery
- Deterministic battery and safety check in code, so the safety rule never depends on the AI alone
- Independent AI critic plus a retry loop (maximum 3 attempts)
- Persistent memory of past deliveries using n8n Data Tables
- Human-in-the-loop manager approval form for high-risk deliveries
- Drone type and battery details in the final output
- Separate in-flight monitor for return, land and emergency decisions

## Architecture

### Workflow 1: Drone Medicine Delivery

```
Webhook (delivery request)
   |
   v
Guardrails (is the location allowed?)
   |-- Fail --> Rejected
   |-- Pass
   v
Order --> Past Deliveries (memory)
   |
   v
Planner (AI agent: weather tool + drone tool)
   |
   v
Format Output --> Battery Check --> Critic (AI) --> Review Result --> Plan Safe?
                                                                        |
          +----------- false: Retry? (max 3 tries) ---------------------+
          |                  |-- yes: back to Planner
          |                  |-- no: Blocked
          |
          +-- true
              v
        Risk Check --> High Risk?
                         |-- yes --> Manager Approval --> Approved?
                         |                                  |-- yes --> Dispatch
                         |                                  |-- no  --> Cancelled
                         |-- no -------------------------------------> Dispatch
                                                                          |
                                                                          v
                                                                    Save Delivery
```

### Workflow 2: Drone In-Flight Monitor

```
Webhook (telemetry) --> Flight Monitor --> Needs Alert? --> Alert Manager
```

## Workflow Steps

| Step | Node(s) | What it does |
|---|---|---|
| 1. Webhook | `Webhook` | Receives the delivery request as JSON |
| 2. Guardrail | `Guardrails`, `Rejected` | Allows only approved villages and stops anything else |
| 3. Planner | `Order`, `Past Deliveries`, `planner`, `check_weather`, `check_drone`, `Format Output` | The AI agent reads the order, the weather and the fleet, then selects a drone |
| 4. Critic | `Battery Check`, `Critic`, `Review Result` | Code verifies load, wind and battery. A second AI agent reviews the plan |
| 5. Loop | `Plan Safe?`, `Retry?`, `Blocked` | Unsafe plans go back to the planner with feedback, up to 3 times |
| 6. Memory and approval | `Risk Check`, `High Risk?`, `Manager Approval`, `Approved?`, `Dispatch`, `Cancelled`, `Save Delivery` | Flags high-risk deliveries, asks the manager to approve, then dispatches and saves to memory |

## Drone Fleet and Selection Rules

| Drone ID | Type | Max load | Range at 100% | Max wind | Best for |
|---|---|---|---|---|---|
| Q-01 | Quadcopter | 1 kg | 10 km | 25 km/h | Small, nearby orders |
| H-01 | Hexacopter | 3 kg | 20 km | 35 km/h | Heavier medicine |
| V-01 | Fixed-wing VTOL | 2 kg | 60 km | 45 km/h | Far villages |

A drone is **eligible** only if all three conditions hold:

1. Order weight is within the drone's max load
2. Current wind is within the drone's max wind
3. Battery is at least the battery needed (see below)

From eligible drones, the planner chooses the first in this order: **Quadcopter, Hexacopter, VTOL**. If none is eligible, the delivery is blocked.

## Battery Logic

```
trip battery   = (distance_km x 2) / range_km x 100
battery needed = trip battery + 20  (safety reserve)
battery left   = battery now - trip battery
```
The trip is counted as a round trip, and a 20% reserve is always kept.

### Worked example 1: 1.5 kg, 6 km

| Drone | Load OK? | Trip battery | Needed | Battery now | Result |
|---|---|---|---|---|---|
| Quadcopter | No (max 1 kg) | 120% | 140% | 100% | Rejected |
| **Hexacopter** | Yes | 60% | 80% | 100% | **Selected, 40% left** |
| VTOL | Yes | 20% | 40% | 90% | Eligible, but later in the order |

### Worked example 2: 1.5 kg, 15 km

| Drone | Load OK? | Trip battery | Needed | Battery now | Result |
|---|---|---|---|---|---|
| Quadcopter | No | 300% | 320% | 100% | Rejected |
| Hexacopter | Yes | 150% | 170% | 100% | Rejected: not enough range |
| **VTOL** | Yes | 50% | 70% | 90% | **Selected, 40% left** |

## Fully Drained Battery Handling

A drone must never be allowed to reach 0% in the air. The project handles it in three layers.

### Layer 1: Before takeoff

`Battery Check` rejects any drone below the battery needed. A drone at **0%** gets the status `DRAINED - cannot take off` and the plan goes back to the planner, which picks another drone.

| Round | Drone | Battery | Needed | Result |
|---|---|---|---|---|
| 1 | Hexacopter | 0% | 80% | Rejected: fully drained |
| 2 | VTOL | 90% | 40% | Approved, 70% left after the trip |

### Layers 2 and 3: During flight

Handled by the [In-Flight Battery Monitor](#in-flight-battery-monitor) below.

## In-Flight Battery Monitor

The monitor receives telemetry from the drone (battery, distance from base, drain rate) and returns one decision.

| Condition | Action |
|---|---|
| Battery above what is needed to return plus 10% margin | `CONTINUE` |
| Battery at or below what is needed to return plus 10% | `RETURN` to base |
| Battery 15% or less | `LAND` at the nearest safe point |
| Battery 0% or power lost | `EMERGENCY`: alert the manager and send a backup drone |

**Example:** a Hexacopter draining 10% per km, with a 10% margin.

| Distance from base | Battery left | Needed to return plus 10% | Decision |
|---|---|---|---|
| 2 km | 60% | 30% | Continue |
| 3 km | 50% | 40% | Continue |
| 3.5 km | 45% | 45% | **Turn back** |
| 5 km | 14% | 60% | **Land** |
| 5 km | 0% | 60% | **Emergency, backup drone sent** |

> n8n does not physically fly the drone. The drone's own flight controller performs the landing or return. n8n receives the telemetry, makes the decision, alerts the manager and arranges a backup drone.

## Tech Stack

- **n8n** (workflow automation, AI Agent, Wait form, Data Tables)
- **Google Gemini** chat model (planner and critic)
- **JavaScript** (Code nodes for guardrail, battery and risk logic)
- **JSON** (webhook requests and workflow exports)

## Setup

### Prerequisites

- An n8n account (cloud or self-hosted)
- A Google Gemini API key from Google AI Studio

### Steps

1. **Import the workflows:** in n8n, choose **Create workflow, then Import from file**, and import both files from the `workflows/` folder.
2. **Add credentials:** create a **Google Gemini (PaLM) API** credential with your API key. Select it in each Gemini Chat Model node (three in total: Guardrails, planner, Critic).
3. **Create the memory table:** open **Overview, then Data tables**, create a table named `delivery_history`, and add these String columns:

   `village`, `drone_id`, `drone_type`, `battery_after_trip`, `approval`, `status`

4. **Select the table** in the `Past Deliveries` and `Save Delivery` nodes.
5. **Allowed villages:** edit the Guardrails prompt to list your approved villages. The default is `Village A`, `Village B` and `Village C`.
6. **Webhook URL:** copy the URL from the `Webhook` node to use in requests.

## Running and Testing

### Run the delivery workflow

1. Click **Listen for test event** on the `Webhook` node.
2. Send a POST request to the Test URL (see [Sample Input](#sample-input-and-output)). An HTTP Request node in a second n8n workflow works well for this.
3. For high-risk orders the workflow pauses at `Manager Approval`. Open the form link shown in that node and choose **Approve** or **Reject**.

### Test cases

| Test | Input change | Expected result |
|---|---|---|
| Normal delivery | Default sample | Hexacopter, 40% battery left, manager approval |
| Blocked village | `village: "Village Z"` | `Rejected` |
| Long distance | `distance_km: 15` | VTOL, 40% battery left |
| Drained drone | Hexacopter battery set to `0` | Hexacopter rejected, VTOL chosen |
| Manager rejects | Choose **Reject** on the form | `Cancelled by manager` |
| Low risk | `urgency: "low"` | No approval needed, `Auto-approved (low risk)` |
| Too heavy for all drones | `weight_kg: 3.5` | `Delivery blocked: no safe drone found` after the retries |

### Test the in-flight monitor

Send telemetry to the monitor webhook, or edit the `Sample Telemetry` node:

```json
{
  "drone_id": "H-01",
  "drone_type": "Hexacopter",
  "village": "Village A",
  "battery_now": 0,
  "distance_from_base_km": 5,
  "drain_per_km": 10
}
```

Expected: `action: EMERGENCY` with backup drone `V-01 (VTOL)`.

## Sample Input and Output

### Input (POST to the webhook)

```json
{
  "village": "Village A",
  "medicine": "Insulin",
  "weight_kg": 1.5,
  "distance_km": 6,
  "urgency": "high"
}
```

### Output (after manager approval)

```json
{
  "status": "Dispatched",
  "village": "Village A",
  "drone_id": "H-01",
  "drone_type": "Hexacopter",
  "reason": "1.5 kg exceeds the Quadcopter's 1 kg limit; Hexacopter is eligible with 100% battery against 80% needed",
  "battery_now": "100%",
  "battery_after_trip": "40%",
  "approval": "Approved by manager"
}
```

### Output (blocked village)

```json
{
  "status": "Rejected",
  "reason": "Delivery not allowed to this location"
}
```
## Repository Structure

```
drone-medicine-delivery/
|-- README.md
|-- workflows/
|   |-- drone-medicine-delivery.json
|   `-- drone-in-flight-monitor.json
`-- screenshots/
    |-- main-workflow.png
    |-- monitor-workflow.png
    |-- final-output.png
    `-- drained-battery-test.png
```
## Security Notes

- The exported workflow JSON contains only the credential **name and ID**, never the API key.
- Never paste an API key into a Code node or an HTTP Request header.
- Before publishing, search the exported files for `AIza` (the start of a Gemini key) to confirm no key is present.
- Remove any form or webhook URLs that include a `signature` parameter from screenshots and notes.
- If a key is ever exposed, delete it in Google AI Studio and create a new one.

## Limitations and Future Work

- Weather and drone fleet data are **sample values** inside Code Tool nodes. A production version would use a weather API (for example Open-Meteo) and a fleet database.
- The wind speed and drain rate are fixed assumptions.
- Battery drain is treated as linear with distance. Real drain also depends on payload, wind direction and temperature.
- n8n makes decisions but does not control the drone hardware. A real system needs a flight controller and a telemetry link.

Possible improvements:

- Live weather and a real fleet database
- Notifications to the manager by email or WhatsApp
- A dashboard of deliveries from the `delivery_history` table
- Automatic dispatch of the backup drone after an emergency alert

## Author

Built by **Greshika R** as a learning project on agentic AI workflows in n8n.
