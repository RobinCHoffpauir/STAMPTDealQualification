# STAMPT Deal Qualifier

A deal qualification tool built for usage-based API sales.

## What is STAMPT?

STAMPT is a qualification methodology designed specifically for consumption-based sales where a signed deal with low usage is a failure. Each letter represents a critical element that must be validated before advancing a deal:

| Element | Question to Answer |
|---------|-------------------|
| **S**pend | Is there budget allocated? Can they actually pay for this? |
| **T**imeline | What's driving the timeline? Is there a compelling event? |
| **A**uthority | Who owns the decision? Are they aligned? |
| **M**etrics | How much will they use? What's the API volume? |
| **P**ain | Is this mission-critical or nice-to-have? |
| **T**echnical Aptitude | Can they actually implement? Do they have dev resources? |

## Features

- **Visual Scorecard**: Track validation status (Validated / Partial / Missing) for each STAMPT element
- **Deal Health Meter**: Instant qualification status based on your inputs
- **Discovery Question Bank**: 28 pre-built questions mapped to STAMPT elements
- **Notes Capture**: Record answers directly in the tool for each question
- **Filter by Element**: Focus on questions for specific STAMPT gaps
- **Export/Copy**: Full report with all notes included for CRM or email

## How to Use

1. Open the HTML file in any browser (no server required)
2. Enter deal info: Company, Industry, Est. ARR
3. Work through discovery questions and record notes
4. Mark each STAMPT element as Validated, Partial, or Missing
5. Export or copy the full qualification report

## Qualification Thresholds

| Score | Status | Action |
|-------|--------|--------|
| 5-6/6 Validated | 🚀 Qualified | Push to close |
| 3-4/6 Validated | ⚠️ Risky | Fill gaps before advancing |
| 0-2/6 Validated | 🚫 Not Qualified | Deprioritize or kill |

## Data Storage

All deal data is stored in your browser's localStorage. Data persists between sessions but is specific to that browser/device. Use Export to save a permanent copy.

## Files

- `STAMPT_dealqualification.html` - The full tool (single file, no dependencies)

## Built For

Navagis Sales Team - North America

---

*"In usage-based sales, a signed deal with low consumption is a failure."*
