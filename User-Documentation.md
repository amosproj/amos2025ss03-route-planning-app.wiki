# 📘 User Documentation

Welcome to the **Smart Route Planning**. This guide walks you through how to use the application to upload data, view appointments, and generate optimized service routes.

---

## 🏠 Home Page

The **Home Page** is your entry point to the system.

### 🔼 Upload Data

You can upload two types of CSV files:

- **Appointment Data** – Includes job information (e.g., location, time window).
- **Company Info Data** – Contains company locations and configuration details.

<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/home-page.png">
</div>

**N.B.** Once uploaded, the system will store data.

---

## 📅 Calendar Page

After uploading your data, you’ll be taken to the **Calendar Page**.

### 🔍 View Jobs and Vehicles

- Each calendar date displays the number of **appointments** and **available vehicles**.
- This gives a quick overview of workload distribution.
- Click on any date to open the **Map View Page** for that day’s appointments.

<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/calender-page.png">
</div>

---

## 🗺️ Map View Page

This is the core page for route planning and optimization.

### ✅ Select Appointments

- A list of appointments appears in the sidebar.
- You can **select or deselect** specific jobs to include in optimization.
- **Change Start/Finish Address** – Set custom start and end points for the route.
- **Set Number of Workers** – Specify how many workers/vehicles will be used.

### 🚀 Start Optimization

- Click **"Start Optimization"** to begin route generation.
- The system will calculate the optimal paths for the selected jobs and workers.

<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/map-view-appointment-page.png">
</div>

---

## 🧭 Viewing Results

Once optimization is complete, the routes are displayed on the map.

### 🔀 Tab View: Appointments vs Routes

Use the tab switcher in the sidebar:

- **Appointments Tab** – View all appointments and selection status.
- **Routes Tab** – View optimized routes with additional controls.

In the **Routes Tab**:

### 🕒 Timeline View
- Each route is shown in a **timeline view**, representing job order and timing.
- You can **toggle visibility** of any route to show/hide it on the map.

### 💾 Download Options
- Download **individual route data** one by one.
- Download **all route data** at once in a batch.

<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/screentshots/map-view-routes-page.png">
</div>
