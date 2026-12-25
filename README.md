# Caterly

An AI-powered event catering planning and recommendation system. First-semester graduation project (GP1), Information Systems, College of Computer and Information Sciences, IMSIU.

> **This repository covers GP1 — the analysis and documentation phase.** It presents the problem, the process models, and the project plan. The actual system implementation is carried out in GP2, where the project will be built and further enhanced.

## Problem

Planning catering for an event is largely manual. Customers browse caterers on their own, compare menus and prices by hand, and estimate how much food to order from personal judgment — which often leads to over-ordering and food waste, difficulty staying within budget, and dietary or allergy needs being recorded only as free-text notes.

## Solution

Caterly is a platform that supports the whole catering request process. It estimates the amount of food needed from the number of guests and the event type, filters menus by budget, dietary needs and allergies, and generates personalized recommendations instead of leaving the customer to search and compare manually. The request is then sent to the catering provider with all the details in one place.

## Project management

The work was organized with a Work Breakdown Structure and scheduled across the 16 weeks of GP1.

**Gantt chart**

![Caterly GP1 Gantt chart](diagrams/gantt-chart.png)

## Process models (BPMN)

**As-Is — the current process**

How event catering is booked today using existing platforms, with the manual steps and weaknesses that motivate the project.

![As-Is catering booking process](diagrams/as-is-process.png)

**To-Be — the proposed process with Caterly**

The improved process, where the platform estimates quantities, filters by budget and dietary needs, and recommends options automatically.

![To-Be catering request process with Caterly](diagrams/to-be-process.png)

## Status

**GP1 — Analysis and documentation (this repository): complete.** This stage covered the problem definition, background studies, requirements gathering, the As-Is and To-Be process models, the project plan (WBS and Gantt chart), and a use case diagram.

**GP2 — Implementation (next stage): upcoming.** The next phase builds the actual system — detailed design, database, and interfaces — then develops, tests, and enhances Caterly based on the GP1 documentation. This repository will be expanded as GP2 progresses.
