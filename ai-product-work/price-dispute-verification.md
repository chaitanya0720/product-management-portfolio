# LLM-assisted OTA price dispute verification

**Type:** work at FabHotels / TravelPlus · **My part:** scoping and prompt logic

This is a short, sanitised summary. Internal documents, prompts and data are not published.

## Problem
When a user disputes a price using another travel site's (OTA) offer, someone must check that the offer is real and comparable. Weak checks let unverified price overrides through.

## Approach
A Gemini-based agent compares the OTA screenshot with the company's own booking data across 6+ parameters and returns a match or confidence score.

**Why an LLM:** screenshots vary in layout and wording, which makes fixed parsing rules brittle.

## Reported outcome
About 30% fewer unverified price overrides (self-reported).

## How I would evaluate a system like this
*This section is my current thinking. It does not describe the internal implementation.*
- A labelled set of past cases, including edited and out-of-date screenshots.
- False approvals tracked separately from false rejections, since their costs differ.
- Low-confidence or unreadable cases sent to a person.
- Checks on dates, room type, occupancy, meal plan, taxes and cancellation terms so offers are truly comparable.
- Privacy review for personal details visible in screenshots.
