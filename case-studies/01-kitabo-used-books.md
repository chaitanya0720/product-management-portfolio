# Kitabo: a used-textbook marketplace

**Type:** APM take-home assignment (2026) · **Role:** sole author · **Status:** concept

## Problem
Students sell books to local shops for a fraction of their value, while other students struggle to find the right edition second-hand. *(Framing assumption, not yet validated by research.)*

## Primary user
A college student. General readers and declutterers were identified but deliberately deferred.

## Key decisions
| Decision | Reason | Trade-off |
|---|---|---|
| Search by university, course and edition | Title search does not answer "which book do I need this semester?" | Sellers must tag more fields |
| ISBN scan to auto-fill listings | Lowers seller effort, so supply can grow | Needs manual fallback for unmatched books |
| Condition checklist plus mandatory photos | Gives buyers a clearer signal than a star rating | Slower listing |
| Suggested price from MRP and condition | Gives both sides a reference point | Formula needs validation |
| Payment held until delivery is confirmed | Protects buyers | Sellers wait for money |

**Out of scope for v1:** rentals, exchanges, eBooks, new books, subscriptions.

## Core flow
```mermaid
flowchart LR
  A[Set university and course] --> B[Filtered search] --> C[Book detail]
  C --> D[Chat or offer] --> E[Pay, held] --> F[Delivery confirmed] --> G[Seller paid]
```

## Success metrics (proposed)
Listings per week, search-to-chat rate, chat-to-order rate, sellers listing again within 90 days, disputes per 100 orders.

## What I would do next
Interview student buyers and sellers, test whether courier cost makes low-priced books unviable, and consider same-campus handover.
