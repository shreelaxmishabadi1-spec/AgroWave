# 🌾 AgroWave – Smart Farming Dashboard

<p align="center">
  <strong>An Intelligent Digital Platform for Modern Agriculture</strong>
</p>

<p align="center">
  Smart Farm Monitoring • Land Management • Weather Intelligence • Market Analysis
</p>

---

## 📌 Table of Contents

1. [Introduction](#-introduction)
2. [Problem Statement](#-problem-statement)
3. [Project Objectives](#-project-objectives)
4. [Key Features](#-key-features)
5. [System Architecture](#-system-architecture)
6. [Working of the Project](#-working-of-the-project)
7. [Technology Stack](#-technology-stack)
8. [Hardware Requirements](#-hardware-requirements)
9. [Software Requirements](#-software-requirements)
10. [Project Structure](#-project-structure)
11. [Installation and Setup](#-installation-and-setup)
12. [Environment Configuration](#-environment-configuration)
13. [Application Modules](#-application-modules)
14. [Data Management](#-data-management)
15. [Future Enhancements](#-future-enhancements)
16. [Current Limitations](#-current-limitations)
17. [License](#-license)
18. [Acknowledgements](#-acknowledgements)

---

## 🌱 Introduction

AgroWave is a web-based smart farming dashboard designed to simplify agricultural management through modern web technologies.

Agriculture involves several important activities, including monitoring soil conditions, managing agricultural land, checking weather conditions, tracking crop prices, planning farming activities, and maintaining agricultural inventory.

Managing these activities separately can be time-consuming and difficult.

AgroWave brings these essential agricultural operations together in a single digital platform. It provides an interactive dashboard where users can monitor farm information, visualize agricultural data, manage farming activities, and access useful insights.

The platform is designed with an Indian agricultural context, incorporating crop information, mandi markets, agricultural pricing, and Indian currency representation.

**AgroWave aims to make agricultural information more accessible, organized, and easier to understand through technology.**

## 🎯 Problem Statement

Farmers frequently depend on different sources and tools to manage their agricultural activities.

Some of the common challenges include:

- Difficulty in monitoring soil and field conditions.
- Lack of centralized agricultural information.
- Difficulty in tracking crop market prices.
- Challenges in organizing farming activities.
- Limited visibility into agricultural inventory.
- Difficulty in understanding agricultural data and trends.

AgroWave addresses these challenges by providing a centralized web-based platform for agricultural monitoring and farm management.

## 🎯 Project Objectives

- Develop a centralized smart farming dashboard.
- Provide interactive field and land monitoring.
- Visualize soil moisture, temperature, crop health, and soil conditions.
- Display agricultural market and mandi price information.
- Provide weather-related agricultural advisories.
- Help organize farming activities through a crop calendar.
- Simplify agricultural inventory management.
- Generate notifications for important farming updates.
- Develop a responsive and user-friendly interface.
- Demonstrate how modern web technologies can support digital agriculture.

## ✨ Key Features

| Feature | Description |
|---|---|
| Smart Dashboard | Displays farm statistics, field conditions, alerts, and activities. |
| Field Monitoring | Displays soil moisture, temperature, pH, NPK values, and crop health. |
| Land Management | Provides map-style visualization of agricultural plots. |
| Land Intelligence | Displays detailed field information, trends, and visualization options. |
| Weather Intelligence | Provides weather information and predefined farming advisories. |
| Market Intelligence | Displays crop prices, mandi information, and price trends. |
| Profit/Loss Calculator | Estimates agricultural profit or loss using expenses and revenue. |
| Crop Calendar | Organizes planting, irrigation, fertilization, and harvesting activities. |
| Inventory Management | Helps monitor agricultural supplies and stock levels. |
| Notifications | Displays alerts and important agricultural updates. |
| Contact Module | Allows users to submit queries through an email-enabled contact form. |

## 🏗️ System Architecture

AgroWave follows a modular, component-based architecture built using Next.js and React.

The architecture separates the user interface, application logic, state management, data handling, and external service communication.

### Architecture Diagram

```mermaid
flowchart TD
    A["Farmer / User"] --> B["Web Browser"]
    B --> C["Next.js Application"]
    C --> D["React Components"]
    D --> E["Dashboard Modules"]

    E --> F["Field Monitoring"]
    E --> G["Land Management"]
    E --> H["Weather Intelligence"]
    E --> I["Market Intelligence"]
    E --> J["Crop Calendar"]
    E --> K["Inventory Management"]

    E --> L["Zustand State Management"]
    L --> M["Browser Local Storage"]

    E --> N["Simulated Agricultural Data"]
    E --> O["Charts and Visualizations"]

    E --> P["Next.js API Routes"]
    P --> Q["Resend Email Service"]
    Q --> R["Email Notifications"]
```

### Architecture Components

**1. Presentation Layer**

Responsible for displaying the application interface.

Technologies:
- Next.js
- React
- TypeScript
- Tailwind CSS
- Lucide React

**2. Application Layer**

Responsible for the main functionality of the platform.

It includes:
- Dashboard management.
- Field monitoring.
- Land management.
- Weather information.
- Market analysis.
- Crop scheduling.
- Inventory management.

**3. State Management Layer**

Zustand is used to manage shared application data.

The persist middleware stores supported state in browser local storage, allowing data to remain available after refreshing the application.

**4. Data Layer**

The current implementation uses:
- Predefined agricultural data.
- Simulated sensor readings.
- Sample weather information.
- Sample mandi prices.
- Browser-based persistent storage.

**5. API and External Service Layer**

Next.js API routes handle supported backend operations, including email-related requests.

The Resend service is used for email delivery when properly configured.

**Note:** The current version does not use a dedicated database or physical IoT sensor integration. Agricultural readings and selected market and weather information are simulated or demonstration data.

## ⚙️ Working of the Project

The working process of AgroWave can be explained in the following steps.

### Step 1: User Access

The farmer opens the AgroWave application through a web browser.

The Next.js framework loads the application and displays the dashboard.

### Step 2: Dashboard Initialization

The application initializes its components and loads the available agricultural information.

Zustand manages shared application state.

### Step 3: Field Monitoring

Users can access individual agricultural plots and view information such as:

- Soil moisture percentage.
- Crop health percentage.
- Temperature.
- Soil pH.
- Nitrogen levels.
- Phosphorus levels.
- Potassium levels.
- Pest risk indicators.

### Step 4: Data Visualization

Agricultural information is represented using:

- Interactive charts.
- Graphs.
- Progress indicators.
- Summary cards.
- Map-style visualizations.

This makes agricultural information easier to understand.

### Step 5: Farm Management

Users can manage agricultural plots, organize farming activities, maintain inventory information, and monitor upcoming tasks.

### Step 6: Weather Intelligence

The weather module displays demonstration weather information and predefined advisories based on available conditions.

### Step 7: Market Intelligence

The market module displays sample crop prices, mandi information, and price trends.

Users can also calculate estimated agricultural profit or loss.

### Step 8: State Management and Storage

Zustand manages shared application data.

The persist middleware stores supported information in browser local storage, helping retain data across page refreshes.

### Step 9: Email Communication

The contact module communicates with a Next.js API route.

The API route uses the Resend service to deliver emails when the required configuration is available.

## 🛠️ Technology Stack

AgroWave uses modern frontend and backend technologies.

| Category | Technology |
|---|---|
| Framework | Next.js 14
