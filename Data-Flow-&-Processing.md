# Data Flow & Processing

This page explains how data moves through the NoraCivilis system and how engines interact through the Core Engine.

---

## Step 1 — Input Received

The system receives a prompt or structured input.

Example:
---

## Step 2 — Core Engine Dispatch

The Core Engine sends the input to all relevant engines.

---

## Step 3 — Engine Processing

Each engine:

- Processes the input independently  
- Generates structured JSON  
- Returns output to the Core Engine  

---

## Step 4 — Output Merging

The Core Engine merges all engine outputs into a unified civilization model.

---

## Step 5 — Final Output

The system returns a complete JSON structure containing:

- Identity  
- Mission  
- Strategy  
- Tactics  
- Knowledge  
- Reasoning  
- Memory  
- Evolution  

This creates a full civilization snapshot.