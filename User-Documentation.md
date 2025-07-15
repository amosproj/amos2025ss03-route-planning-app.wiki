# User Guide

Welcome to the **Smart Route Planning**. This guide walks you through how to use the application to upload data, view appointments, and generate optimized service routes.

---

## Home Page

The **Home Page** is your starting point in the Smart Route Planning system.

### Upload Appointment Data

You can upload a single **CSV file** containing **appointment data**. This file should include job-related information such as:
appointment_start,appointment_end,street,zip_code,city,number_of_workers,service_time,skills_needed
- Start and end address
- Street, zip code, and city
- Number of workers required
- Skills needed

Once the CSV is uploaded, the system processes and stores the data for use in route optimization.

<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/home-page/home.png">
</div>

---

## Calendar Page

The **Calendar Page** provides a monthly overview of all appointments and allows you to manage and plan routes efficiently.

### Key Features

- View all **appointments** for the selected month.
- Navigate between months to explore past or upcoming schedules.
- See which days already have **optimized routes**.
- Click on a day to open the **Map View Page** or **Daily Plan View Page**.
- Click on the **week number** (left side) to open the **Week View**.
- Toggle **Multiple Selection** (top right) to enable selecting multiple days for batch optimization.

<div align="center">
  <img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/calender-page/calender-selection.png">
</div>

### Appointment Details Modal

By clicking on the number of appointments on a specific day, a modal appears showing detailed job information for that date.

Features of the modal include:

- A searchable list of appointments
- Ability to search by address or keyword
- Display of relevant job metadata

<div align="center">
  <img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/calender-page/calender-jobs.png" width="500">
</div>

---

## Week View & Multi Days View

The **Week View** and **Multi Days View** pages allow users to manage optimization across multiple days at once. These views provide a high-level overview of the optimization status for a range of dates and enable batch operations.

### Features

- View appointment and route status across multiple days.
- Click **Verify Appointments** to validate all addresses.
- Click **Start Optimization** to begin optimization for the selected days.
- Address verification and optimization status are shown for each day:
  - 🟡"Pending" if no verification or optimization has been initiated.
  - ❌"Failed" if the address validation or optimization failed.
  - ✅"Success" if the process completed without errors.

- If address verification fails for a specific day, users can:
  - Click on that day to open the **Map View Page**.
  - Uncheck or adjust the problematic addresses before retrying.

- After successful optimization, the **Vehicle Routes Matrix** will be displayed for that day, showing route distribution across available vehicles.

<div align="center">
  <img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/week-multidays-view-page/mutiple-days.png">
</div>

---

## Map View Page

This is the core page for route planning and optimization.

### Select Appointments

- A list of appointments appears in the sidebar.
- You can **select or deselect** specific jobs to include in optimization.
- **Change Start/Finish Address** – Set custom start and end points for the route.
- **Set Number of Workers** – Specify how many workers/vehicles will be used.

### Start Optimization

- Click **"Start Optimization"** to begin route generation.
- The system will calculate the optimal paths for the selected jobs and workers.

<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/map-view-appointment-page.png">
</div>

---

## Viewing Results

Once optimization is complete, the routes are displayed on the map.

### Tab View: Appointments vs Routes

Use the tab switcher in the sidebar:

- **Appointments Tab** – View all appointments and selection status.
- **Routes Tab** – View optimized routes with additional controls.

In the **Routes Tab**:

### Timeline View
- Each route is shown in a **timeline view**, representing job order and timing.
- You can **toggle visibility** of any route to show/hide it on the map.

### Download Options
- Download **individual route data** one by one.
- Download **all route data** at once in a batch.

<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/map-view-routes-page.png">
</div>
