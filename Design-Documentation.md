# Design Documentation
## Summary of the Technology Stack
### Frontend Application
* TypeScript - Strongly typed programming language that builds on JavaScript
* ReactJS - Frontend library for building user interfaces
* Tailwind CSS - Utility-first CSS framework for rapid UI development
* Shadcn UI - Component library built on Tailwind CSS (replacing JoyUI from initial plan)
* Tanstack Router - Type-safe routing for React applications
* Tanstack Query - Data synchronization library for fetching, caching, and updating data
* Google Maps API - Provides maps visualization and route rendering
### Backend Application
* Python - Programming language for the backend logic
* FastAPI - High-performance web framework for building APIs
* Google OR-Tools - Optimization library for solving route planning problems
* Google Maps Distance Matrix API - Provides accurate travel distances and times
* Overview Diagram of Code Components (Static View)


### Frontend
The frontend of the application is built using Shadcn UI for accessible, consistent components and styled with Tailwind CSS. The layout includes key components such as a Map View (for visualizing routes), Schedule View (daily plans), Worker Details (individual schedules), and a Solution Comparison tool. Navigation is handled with Tanstack Router for type-safe routing. Data fetching and caching are managed with React Query, with local state handling for UI preferences and input validation via an Input Analyzer. The Google Maps integration enables route visualization, map controls, and geocoding for address-to-coordinate conversion.

### Backend
The backend is built with FastAPI to provide high-performance RESTful endpoints. Core business logic is organized into service classes, data models for validation, and shared utilities. The optimization engine uses Google OR-Tools with separate solvers for fixed and flexible scheduling, supported by a constraints handler and a route calculator. External services include a Google Maps API client for distance matrix calculations and modules for importing/exporting JSON data.

## Components
<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/architecture/Tech%20Stack.jpg">
</div>

## Runtime Scenarios
### *Scenario 1: Job Optimization with Fixed Scheduling
<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/architecture/Scenario%201_%20Job%20Optimization%20with%20Fixed%20Scheduling.jpg" width="700">
</div>

### Scenario 2: Flexible Scheduling Optimization
<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/architecture/Scenario%202_%20Flexible%20Scheduling%20Optimization.jpg" width="700">
</div>

### Solution Comparison and Selection
Solution Comparison and Selection
<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/architecture/Solution%20Comparison%20and%20Selection.jpg" width="700">
</div>