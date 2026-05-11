# How to Add a New Engine

This guide explains how developers can add new engines to NoraCivilis while maintaining architectural consistency.

---

## Step 1 — Create a New Directory

Inside the `engine/` folder, create a new directory:

---

## Step 2 — Create the Engine File

Inside the folder, create:

This file must export a function:

---

## Step 3 — Register the Engine

Open:

Add your engine to the engine list:

And include it in the execution pipeline.

---

## Step 4 — Follow the Rules

- Must return JSON  
- Must not call other engines  
- Must be deterministic  
- Must have clear input/output  

---

## Step 5 — Test the Engine

Run:

Verify the engine output is valid and structured.

---

Your engine is now part of the civilization system.