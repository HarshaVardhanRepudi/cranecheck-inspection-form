# CraneCheck — JSON-Driven Site Inspection Form

A dynamic job site inspection form for crane operations built with JSON, HTML, and CSS.

## Live Demo
[Click here to view live](https://cranecheck-inspection-form.vercel.app)

## What it does
- Form schema and checklist are defined in a JSON config object
- Renders 10-item safety checklist dynamically from JSON
- Validates all required fields before submission
- Outputs a complete structured JSON record on submit
- Includes digital signature capture
- Fully responsive — works on mobile and desktop

## Tech used
JSON · HTML · CSS · Vanilla JavaScript

## Why I built this
Built as a demonstration of JSON-driven form rendering for physical operations workflows. Ribbiot builds tools for crane and equipment companies — this project mirrors that exact use case.

## How it works
1. A `FORM_SCHEMA` JSON object defines the form structure and checklist items
2. JavaScript reads the schema and renders the checklist dynamically
3. On submission, all field values are collected and output as a structured JSON record
4. The JSON output mirrors what a real operations platform would send to a database

## Author
Harsha Vardhan Repudi
