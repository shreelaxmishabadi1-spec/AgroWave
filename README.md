🌱 AgroWave

Smart Agriculture Intelligence & Farm Management Platform

<p align="center">
  <strong>Intelligent Technology for Smarter Agriculture</strong>
</p><p align="center">
  A centralized digital platform for agricultural monitoring, farm management, weather intelligence, market insights and data-driven decision support.
</p><p align="center">
  <a href="https://agro-wave-six.vercel.app">Live Demo</a> •
  <a href="https://github.com/shreelaxmishabadi1-spec/AgroWave">GitHub Repository</a>
</p><p align="center">
  <img src="https://img.shields.io/badge/Next.js-14-black?logo=next.js" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Zustand-State_Management-brown" alt="Zustand"/>
  <img src="https://img.shields.io/badge/Deployment-Vercel-black?logo=vercel" alt="Vercel"/>
</p>---

📑 Table of Contents

No.| Section| No.| Section
01| "Project Overview" (#1--project-overview)| 14| "Installation & Execution" (#14--installation-and-execution)
02| "Key Features" (#2--key-features)| 15| "Deployment Architecture" (#15--deployment-architecture)
03| "Application Modules" (#3--application-modules)| 16| "Testing & Validation" (#16--testing-and-validation)
04| "System Architecture" (#4--system-architecture)| 17| "Performance & Optimization" (#17--performance-and-optimization)
05| "Technology Stack" (#5--technology-stack)| 18| "Security Considerations" (#18--security-considerations)
06| "Hardware Requirements" (#6--hardware-requirements)| 19| "Implementation Scope" (#19--current-implementation-scope)
07| "Software Requirements" (#7--software-requirements)| 20| "Future Scope" (#20--future-scope)
08| "Project Structure" (#8--project-structure)| 21| "Advantages" (#21--advantages)
09| "State Management" (#9--state-management)| 22| "Limitations" (#22--limitations)
10| "Data Models" (#10--data-models)| 23| "Conclusion" (#23--conclusion)
11| "Data Processing" (#11--data-processing-and-application-logic)| 24| "Project Information" (#24--project-information)
12| "API Documentation" (#12--api-documentation)| | 
13| "Environment Configuration" (#13--environment-configuration)| | 

---

1. 📌 Project Overview

1.1 Introduction

Agriculture is an essential part of the economy, but farm management frequently involves disconnected information sources, manual record-keeping and limited access to organized agricultural insights.

Farmers need to monitor soil conditions, manage irrigation, understand weather patterns, track crop prices, maintain agricultural supplies and schedule farming operations. Managing these activities independently can make agricultural planning difficult.

AgroWave is a web-based Smart Agriculture Intelligence and Farm Management Platform designed to bring these activities together in one centralized digital environment.

The platform provides an interactive dashboard with dedicated modules for agricultural field monitoring, land management, weather information, market intelligence, inventory management, farm scheduling and notifications.

Built using Next.js, React, TypeScript and Zustand, AgroWave demonstrates how modern web technologies can be applied to agricultural information management.

Designed around the Indian agricultural ecosystem, the platform incorporates crop information, Indian currency formatting, Minimum Support Price (MSP) references and agricultural management workflows.

1.2 Project Objectives

- Develop a centralized platform for managing agricultural activities.
- Provide a structured interface for monitoring agricultural plots.
- Display soil and crop-related parameters.
- Support irrigation-related field operations.
- Present weather information for agricultural planning.
- Provide crop pricing and MSP reference information.
- Simplify agricultural inventory management.
- Organize farm activities through a calendar.
- Create a foundation for future IoT and AI integrations.
- Improve accessibility to organized agricultural information.

1.3 Problem Statement

Traditional agricultural management often faces the following challenges:

1. Agricultural information is distributed across multiple platforms.
2. Soil and field conditions are not always monitored systematically.
3. Irrigation and farming activities require manual planning.
4. Weather information may not be connected to farm operations.
5. Farmers may have difficulty organizing agricultural supplies.
6. Crop prices and profitability information can be difficult to compare.
7. Agricultural activities and schedules are often maintained manually.
8. There is a need for a unified interface for managing farm information.

AgroWave addresses these challenges by providing a single digital platform for organizing agricultural information and farm operations.

1.4 Proposed Solution

AgroWave provides a modular agriculture management environment consisting of:

- Farm Dashboard
- Field Monitoring
- Soil Monitoring and Analysis
- Irrigation Management
- Land Management
- Weather Intelligence
- Market Intelligence
- Inventory Management
- Farm Activity Calendar
- Smart Notifications
- Contact and Communication System

Each module focuses on a specific aspect of agricultural management while sharing a consistent application interface and centralized state-management approach.

---

2. 🚀 Key Features

Module| Capabilities
Farm Dashboard| Farm overview, statistics, plot summaries and alerts
Field Monitoring| Soil moisture, temperature, pH, NPK and crop health indicators
Soil Analysis| Soil parameter visualization
Irrigation Management| Irrigation-related operations and auto-irrigation settings
Land Management| Visual plot representation and field status
Weather Intelligence| Forecast presentation and agricultural advisories
Market Intelligence| Crop prices, MSP references and profitability estimation
Inventory Management| Agricultural stock tracking and low-stock indicators
Farm Calendar| Agricultural activity scheduling
Notifications| Important alerts and status updates
Contact System| Contact form and optional email delivery

---

3. 🌾 Application Modules

3.1 Farm Dashboard

The dashboard acts as the primary interface of AgroWave.

It provides a summarized view of agricultural operations and allows users to navigate between different modules.

Functionalities

- Farm overview.
- Agricultural plot summaries.
- Crop-related statistics.
- Soil and field status indicators.
- Weather information overview.
- Market price ticker.
- Notification summaries.
- Quick navigation to other modules.

Purpose: To provide users with a centralized view of their agricultural information without requiring them to open each module individually.

3.2 Field Monitoring

The Field Monitoring module provides a detailed interface for viewing and managing individual agricultural plots.

Parameters displayed

Parameter| Unit| Purpose
Soil Moisture| %| Represents soil moisture level
Temperature| °C| Represents field temperature
Soil pH| pH scale| Represents soil acidity or alkalinity
Nitrogen| Configured concentration unit| Represents nitrogen nutrient information
Phosphorus| Configured concentration unit| Represents phosphorus nutrient information
Potassium| Configured concentration unit| Represents potassium nutrient information
Crop Health| % / indicator| Represents a configured crop health score
Pest Risk| Category| Represents low, medium or high risk classification

Functionalities

- View individual agricultural plots.
- Select and switch between plots.
- Display field parameters.
- Update supported sensor values.
- Perform irrigation operations.
- Toggle auto-irrigation settings.
- Add new plots.
- Delete existing plots.
- View crop health indicators.
- Display field status.

Implementation note: The current application uses configured and simulated field data. The presence of sensor parameters in the interface does not mean physical sensors are currently connected.

3.3 Soil Monitoring and Analysis

The soil monitoring interface presents important soil-related parameters in an organized format.

Soil Moisture

Represents the amount of water present in the soil relative to the configured moisture scale.

Soil pH

Represents the acidity or alkalinity of the soil.

- pH below 7: Acidic.
- pH around 7: Neutral.
- pH above 7: Alkaline.

NPK Parameters

NPK represents three primary plant nutrients:

- Nitrogen (N): Supports vegetative growth.
- Phosphorus (P): Supports root development and energy transfer.
- Potassium (K): Supports plant development and stress tolerance.

The application presents these parameters as agricultural information for monitoring and planning.

3.4 Irrigation Management

The irrigation interface provides controls for managing irrigation-related operations.

Functionalities

- Irrigate individual plots.
- Trigger irrigation-related actions.
- Support bulk irrigation operations.
- Enable or disable auto-irrigation settings.
- Update supported plot information.
- Display moisture-related status.

Proposed future enhancement

Physical irrigation automation can be implemented using soil moisture sensors, microcontrollers, relay modules and water pumps.

The existing auto-irrigation setting is an application-level control and should not be interpreted as proof of physical pump automation.

3.5 Land Management

The Land Management module provides a visual overview of agricultural plots.

Functionalities

- Display multiple plots.
- View plot information.
- Identify field conditions.
- Display moisture indicators.
- Show crop-related information.
- Visualize field status.

The module helps organize information about different agricultural areas within a farm.

3.6 Weather Intelligence

The Weather Intelligence module presents weather-related information in an agricultural context.

Displayed information

- Maximum temperature.
- Minimum temperature.
- Rain probability.
- Wind speed.
- Humidity.
- Daily weather conditions.
- Seven-day forecast.

Agricultural advisory categories

- Irrigation planning.
- Rainfall-related decisions.
- Fertilizer timing.
- Pesticide application timing.

Current implementation: Forecast information is based on configured application data. A live external weather API integration is a future enhancement.

3.7 Market Intelligence

The Market Intelligence module provides agricultural pricing information and profitability-related calculations.

Features

- Crop price display.
- MSP reference information.
- Mandi-related information.
- Price trend visualization.
- Price ticker.
- Profit and loss estimation.

Supported Crops

Crop| Category
Wheat| Cereal
Rice| Cereal
Maize| Cereal
Soybean| Oilseed
Cotton| Cash crop
Onion| Vegetable
Tomato| Vegetable
Potato| Vegetable

Profitability Calculation

Total Revenue

Total Revenue = Selling Price × Total Quantity Sold

Net Profit

Net Profit = Total Revenue - Total Expenses

Profit Margin

Profit Margin (%) = (Net Profit / Total Revenue) × 100

These calculations provide estimates based on user-entered or configured values, not guaranteed agricultural returns.

Current implementation: Market prices are generated using configured crop reference values and randomized variations. They are not verified real-time government mandi prices.

3.8 Inventory Management

The Inventory Management module helps organize agricultural supplies.

Inventory categories

- Seeds
- Fertilizers
- Pesticides
- Tools
- Fuel

Functionalities

- Add inventory items.
- Update stock quantities.
- Increase stock.
- Decrease stock.
- Delete inventory items.
- Configure minimum stock levels.
- Identify low-stock items.
- Filter by category.
- Generate printable inventory reports.

Low-stock identification

Current Quantity < Minimum Stock Quantity

This helps users identify supplies that may require replenishment.

3.9 Farm Activity Calendar

The calendar provides an organized interface for scheduling agricultural operations.

Supported activity categories

- Irrigation
- Fertilizer application
- Pesticide spraying
- Planting
- Harvesting
- Other activities

Functionalities

- Create agricultural events.
- Assign activities to plots.
- Select activity dates.
- Add descriptions and notes.
- Mark tasks as completed.
- Delete scheduled activities.

3.10 Notification Management

The notification module centralizes application alerts.

Notification types

- Information
- Warning
- Error
- Success

Functionalities

- Display notifications.
- Track unread notifications.
- Mark individual notifications as read.
- Mark all notifications as read.
- Clear notifications.
- Display notification timestamps.

3.11 Contact System

AgroWave includes a contact form connected to a Next.js API route.

Features

- Collect user name.
- Collect email address.
- Collect optional phone number.
- Collect subject and message.
- Validate required fields.
- Optionally send email through Resend.

The contact functionality supports communication between users and the platform team.

---

4. 🏗️ System Architecture

AgroWave follows a modular application architecture.

The system is organized into five primary layers:

1. Presentation Layer
2. Application Layer
3. State Management Layer
4. Data Layer
5. Service Layer

4.1 High-Level Architecture

flowchart TB
    USER["Farmer / User"]
    BROWSER["Web Browser"]

    subgraph PRESENTATION["Presentation Layer"]
        NEXT["Next.js Application"]
        REACT["React Components"]
        UI["User Interface"]
    end

    subgraph APPLICATION["Application Layer"]
        DASH["Dashboard"]
        FIELD["Field Monitoring"]
        LAND["Land Management"]
        WEATHER["Weather Intelligence"]
        MARKET["Market Intelligence"]
        INVENTORY["Inventory Management"]
        CALENDAR["Farm Calendar"]
        NOTIFY["Notification Center"]
    end

    subgraph STATE["State Management Layer"]
        ZUSTAND["Zustand Store"]
        PERSIST["Persist Middleware"]
    end

    subgraph DATA["Data Layer"]
        DEFAULT["Predefined Data"]
        SIMULATED["Simulated Values"]
        LOCAL["Browser Local Storage"]
    end

    subgraph SERVICE["Service Layer"]
        API["Next.js API Routes"]
        RESEND["Resend Email API"]
    end

    USER --> BROWSER
    BROWSER --> NEXT
    NEXT --> REACT
    REACT --> UI

    UI --> DASH
    UI --> FIELD
    UI --> LAND
    UI --> WEATHER
    UI --> MARKET
    UI --> INVENTORY
    UI --> CALENDAR
    UI --> NOTIFY

    FIELD --> ZUSTAND
    INVENTORY --> ZUSTAND
    CALENDAR --> ZUSTAND
    NOTIFY --> ZUSTAND

    ZUSTAND --> PERSIST
    PERSIST --> LOCAL

    FIELD --> DEFAULT
    WEATHER --> DEFAULT
    MARKET --> SIMULATED

    UI --> API
    API --> RESEND

4.2 Layer Description

Layer| Responsibility
Presentation| User interface, navigation, forms, charts and components
Application| Agricultural modules and business logic
State Management| Centralized application state
Data| Predefined data, simulated values and persisted state
Service| API request processing and optional email integration

4.3 Application Workflow

flowchart TD
    A([Start])
    B["Open AgroWave"]
    C["Load Next.js Application"]
    D["Initialize React Components"]
    E["Initialize Agricultural Data"]
    F["Initialize Zustand Store"]
    G["Render Dashboard"]
    H{"Select Module"}

    I["Field Monitoring"]
    J["Weather"]
    K["Market"]
    L["Inventory"]
    M["Calendar"]
    N["Land Management"]
    O["Notifications"]

    P["Perform Operation"]
    Q["Update State"]
    R["Persist Supported Changes"]
    S["Refresh Interface"]

    A --> B --> C --> D --> E --> F --> G --> H

    H --> I
    H --> J
    H --> K
    H --> L
    H --> M
    H --> N
    H --> O

    I --> P
    J --> P
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P

    P --> Q --> R --> S --> G

4.4 Field Monitoring Workflow

flowchart TD
    A([Start]) --> B["Open Field Monitor"]
    B --> C["Load Plot Information"]
    C --> D["Select Agricultural Plot"]
    D --> E["Display Soil and Crop Parameters"]
    E --> F{"User Operation"}

    F --> G["Update Field Data"]
    F --> H["Irrigate Plot"]
    F --> I["Toggle Auto-Irrigation"]
    F --> J["Add or Delete Plot"]

    G --> K["Update Zustand Store"]
    H --> K
    I --> K
    J --> K

    K --> L["Persist Supported Changes"]
    L --> M["Refresh Interface"]
    M --> N([End])

4.5 Inventory Management Workflow

flowchart TD
    A([Start]) --> B["Open Inventory"]
    B --> C["Load Inventory Data"]
    C --> D["Select Inventory Operation"]

    D --> E["Add Item"]
    D --> F["Adjust Quantity"]
    D --> G["Delete Item"]

    E --> H["Update Inventory State"]
    F --> H
    G --> H

    H --> I["Compare Quantity with Minimum Stock"]
    I --> J{"Below Minimum?"}

    J -->|Yes| K["Display Low Stock Status"]
    J -->|No| L["Display Normal Stock Status"]

    K --> M["Persist Changes"]
    L --> M
    M --> N([End])

4.6 Contact API Workflow

flowchart TD
    A([Start]) --> B["User Submits Contact Form"]
    B --> C["POST /api/contact"]
    C --> D["Validate Request"]

    D --> E{"Valid Input?"}

    E -->|No| F["Return Validation Error"]
    E -->|Yes| G["Check Email Configuration"]

    G --> H{"Resend Configured?"}

    H -->|No| I["Acknowledge Locally"]
    H -->|Yes| J["Send Email Through Resend"]

    J --> K{"Email Accepted?"}

    K -->|Yes| L["Return Success"]
    K -->|No| M["Return Delivery Error"]

    F --> N([End])
    I --> N
    L --> N
    M --> N

---

5. 💻 Technology Stack

AgroWave uses a modern JavaScript and TypeScript ecosystem.

5.1 Frontend Technologies

Technology| Purpose
React 18| Component-based user interface
Next.js 14| React framework and application routing
TypeScript 5| Static typing and maintainable code
Tailwind CSS 3.4| Utility-first styling
Framer Motion| Animations and transitions
Lucide React| Interface icons
Recharts| Charts and data visualization

5.2 Backend Technologies

Technology| Purpose
Next.js API Routes| Server-side request handling
Node.js| JavaScript runtime
Resend| Optional transactional email delivery

5.3 State Management and Utilities

Technology| Purpose
Zustand| Global application state
Zustand Persist| Browser state persistence
date-fns| Date formatting and manipulation
clsx| Conditional CSS class management
tailwind-merge| Tailwind class conflict resolution

5.4 Development and Deployment Tools

Tool| Purpose
Visual Studio Code| Code editor
Git| Version control
GitHub| Source code hosting
npm| Dependency management
Vercel| Application hosting and deployment
Browser Developer Tools| Debugging and inspection

---

6. 🔌 Hardware Requirements

6.1 Hardware Requirements for the Current Web Application

The current AgroWave application is a browser-based software project.

It does not require dedicated agricultural hardware to run.

Component| Minimum Requirement| Recommended
Processor| Dual-core processor| Intel Core i3 / AMD equivalent or better
RAM| 4 GB| 8 GB or more
Storage| 1 GB available space| 5 GB available space
Display| 1366 × 768| Full HD display
Internet| Basic internet connection| Stable broadband
Device| Desktop or laptop| Modern desktop or laptop

A smartphone with a modern web browser can also be used to access the deployed application.

6.2 Optional Hardware for Future IoT Integration

The following hardware can be introduced to extend AgroWave into a physical smart agriculture monitoring system.

These are proposed hardware integrations, not hardware currently required or verified as connected to the application.

Hardware| Purpose
ESP32| Microcontroller for sensor data acquisition
Arduino Uno| Alternative microcontroller for prototyping
Capacitive Soil Moisture Sensor| Measures soil moisture
DHT22| Measures temperature and humidity
Soil pH Sensor| Measures soil pH
NPK Sensor| Measures soilcultural context.

Displayed information

- Maximum temperature.
- Minimum temperature.
- Rain probability.
- Wind speed.
- Humidity.
- Daily weather conditions.
- Seven-day forecast.

Agricultural advisory categories

- Irrigation planning.
- Rainfall-related decisions.
- Fertilizer timing.
- Pesticide application timing.

Current implementation: Forecast information is based on configured application data. A live external weather API integration is a future enhancement.

3.7 Market Intelligence

The Market Intelligence module provides agricultural pricing information and profitability-related calculations.

Features

- Crop price display.
- MSP reference information.
- Mandi-related information.
- Price trend visualization.
- Price ticker.
- Profit and loss estimation.

Supported Crops

Crop| Category
Wheat| Cereal
Rice| Cereal
Maize| Cereal
Soybean| Oilseed
Cotton| Cash crop
Onion| Vegetable
Tomato| Vegetable
Potato| Vegetable

Profitability Calculation

Total Revenue

Total Revenue = Selling Price × Total Quantity Sold

Net Profit

Net Profit = Total Revenue - Total Expenses

Profit Margin

Profit Margin (%) = (Net Profit / Total Revenue) × 100

These calculations provide estimates based on user-entered or configured values, not guaranteed agricultural returns.

Current implementation: Market prices are generated using configured crop reference values and randomized variations. They are not verified real-time government mandi prices.

3.8 Inventory Management

The Inventory Management module helps organize agricultural supplies.

Inventory categories

- Seeds
- Fertilizers
- Pesticides
- Tools
- Fuel

Functionalities

- Add inventory items.
- Update stock quantities.
- Increase stock.
- Decrease stock.
- Delete inventory items.
- Configure minimum stock levels.
- Identify low-stock items.
- Filter by category.
- Generate printable inventory reports.

Low-stock identification

Current Quantity < Minimum Stock Quantity

This helps users identify supplies that may require replenishment.

3.9 Farm Activity Calendar

The calendar provides an organized interface for scheduling agricultural operations.

Supported activity categories

- Irrigation
- Fertilizer application
- Pesticide spraying
- Planting
- Harvesting
- Other activities

Functionalities

- Create agricultural events.
- Assign activities to plots.
- Select activity dates.
- Add descriptions and notes.
- Mark tasks as completed.
- Delete scheduled activities.

3.10 Notification Management

The notification module centralizes application alerts.

Notification types

- Information
- Warning
- Error
- Success

Functionalities

- Display notifications.
- Track unread notifications.
- Mark individual notifications as read.
- Mark all notifications as read.
- Clear notifications.
- Display notification timestamps.

3.11 Contact System

AgroWave includes a contact form connected to a Next.js API route.

Features

- Collect user name.
- Collect email address.
- Collect optional phone number.
- Collect subject and message.
- Validate required fields.
- Optionally send email through Resend.

The contact functionality supports communication between users and the platform team.

---

4. 🏗️ System Architecture

AgroWave follows a modular application architecture.

The system is organized into five primary layers:

1. Presentation Layer
2. Application Layer
3. State Management Layer
4. Data Layer
5. Service Layer

4.1 High-Level Architecture

flowchart TB
    USER["Farmer / User"]
    BROWSER["Web Browser"]

    subgraph PRESENTATION["Presentation Layer"]
        NEXT["Next.js Application"]
        REACT["React Components"]
        UI["User Interface"]
    end

    subgraph APPLICATION["Application Layer"]
        DASH["Dashboard"]
        FIELD["Field Monitoring"]
        LAND["Land Management"]
        WEATHER["Weather Intelligence"]
        MARKET["Market Intelligence"]
        INVENTORY["Inventory Management"]
        CALENDAR["Farm Calendar"]
        NOTIFY["Notification Center"]
    end

    subgraph STATE["State Management Layer"]
        ZUSTAND["Zustand Store"]
        PERSIST["Persist Middleware"]
    end

    subgraph DATA["Data Layer"]
        DEFAULT["Predefined Data"]
        SIMULATED["Simulated Values"]
        LOCAL["Browser Local Storage"]
    end

    subgraph SERVICE["Service Layer"]
        API["Next.js API Routes"]
        RESEND["Resend Email API"]
    end

    USER --> BROWSER
    BROWSER --> NEXT
    NEXT --> REACT
    REACT --> UI

    UI --> DASH
    UI --> FIELD
    UI --> LAND
    UI --> WEATHER
    UI --> MARKET
    UI --> INVENTORY
    UI --> CALENDAR
    UI --> NOTIFY

    FIELD --> ZUSTAND
    INVENTORY --> ZUSTAND
    CALENDAR --> ZUSTAND
    NOTIFY --> ZUSTAND

    ZUSTAND --> PERSIST
    PERSIST --> LOCAL

    FIELD --> DEFAULT
    WEATHER --> DEFAULT
    MARKET --> SIMULATED

    UI --> API
    API --> RESEND

4.2 Layer Description

Layer| Responsibility
Presentation| User interface, navigation, forms, charts and components
Application| Agricultural modules and business logic
State Management| Centralized application state
Data| Predefined data, simulated values and persisted state
Service| API request processing and optional email integration

4.3 Application Workflow

flowchart TD
    A([Start])
    B["Open AgroWave"]
    C["Load Next.js Application"]
    D["Initialize React Components"]
    E["Initialize Agricultural Data"]
    F["Initialize Zustand Store"]
    G["Render Dashboard"]
    H{"Select Module"}

    I["Field Monitoring"]
    J["Weather"]
    K["Market"]
    L["Inventory"]
    M["Calendar"]
    N["Land Management"]
    O["Notifications"]

    P["Perform Operation"]
    Q["Update State"]
    R["Persist Supported Changes"]
    S["Refresh Interface"]

    A --> B --> C --> D --> E --> F --> G --> H

    H --> I
    H --> J
    H --> K
    H --> L
    H --> M
    H --> N
    H --> O

    I --> P
    J --> P
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P

    P --> Q --> R --> S --> G

4.4 Field Monitoring Workflow

flowchart TD
    A([Start]) --> B["Open Field Monitor"]
    B --> C["Load Plot Information"]
    C --> D["Select Agricultural Plot"]
    D --> E["Display Soil and Crop Parameters"]
    E --> F{"User Operation"}

    F --> G["Update Field Data"]
    F --> H["Irrigate Plot"]
    F --> I["Toggle Auto-Irrigation"]
    F --> J["Add or Delete Plot"]

    G --> K["Update Zustand Store"]
    H --> K
    I --> K
    J --> K

    K --> L["Persist Supported Changes"]
    L --> M["Refresh Interface"]
    M --> N([End])

4.5 Inventory Management Workflow

flowchart TD
    A([Start]) --> B["Open Inventory"]
    B --> C["Load Inventory Data"]
    C --> D["Select Inventory Operation"]

    D --> E["Add Item"]
    D --> F["Adjust Quantity"]
    D --> G["Delete Item"]

    E --> H["Update Inventory State"]
    F --> H
    G --> H

    H --> I["Compare Quantity with Minimum Stock"]
    I --> J{"Below Minimum?"}

    J -->|Yes| K["Display Low Stock Status"]
    J -->|No| L["Display Normal Stock Status"]

    K --> M["Persist Changes"]
    L --> M
    M --> N([End])

4.6 Contact API Workflow

flowchart TD
    A([Start]) --> B["User Submits Contact Form"]
    B --> C["POST /api/contact"]
    C --> D["Validate Request"]

    D --> E{"Valid Input?"}

    E -->|No| F["Return Validation Error"]
    E -->|Yes| G["Check Email Configuration"]

    G --> H{"Resend Configured?"}

    H -->|No| I["Acknowledge Locally"]
    H -->|Yes| J["Send Email Through Resend"]

    J --> K{"Email Accepted?"}

    K -->|Yes| L["Return Success"]
    K -->|No| M["Return Delivery Error"]

    F --> N([End])
    I --> N
    L --> N
    M --> N

---

5. 💻 Technology Stack

AgroWave uses a modern JavaScript and TypeScript ecosystem.

5.1 Frontend Technologies

Technology| Purpose
React 18| Component-based user interface
Next.js 14| React framework and application routing
TypeScript 5| Static typing and maintainable code
Tailwind CSS 3.4| Utility-first styling
Framer Motion| Animations and transitions
Lucide React| Interface icons
Recharts| Charts and data visualization

5.2 Backend Technologies

Technology| Purpose
Next.js API Routes| Server-side request handling
Node.js| JavaScript runtime
Resend| Optional transactional email delivery

5.3 State Management and Utilities

Technology| Purpose
Zustand| Global application state
Zustand Persist| Browser state persistence
date-fns| Date formatting and manipulation
clsx| Conditional CSS class management
tailwind-merge| Tailwind class conflict resolution

5.4 Development and Deployment Tools

Tool| Purpose
Visual Studio Code| Code editor
Git| Version control
GitHub| Source code hosting
npm| Dependency management
Vercel| Application hosting and deployment
Browser Developer Tools| Debugging and inspection

---

6. 🔌 Hardware Requirements

6.1 Hardware Requirements for the Current Web Application

The current AgroWave application is a browser-based software project.

It does not require dedicated agricultural hardware to run.

Component| Minimum Requirement| Recommended
Processor| Dual-core processor| Intel Core i3 / AMD equivalent or better
RAM| 4 GB| 8 GB or more
Storage| 1 GB available space| 5 GB available space
Display| 1366 × 768| Full HD display
Internet| Basic internet connection| Stable broadband
Device| Desktop or laptop| Modern desktop or laptop

A smartphone with a modern web browser can also be used to access the deployed application.

6.2 Optional Hardware for Future IoT Integration
The following hardware can be introduced to extend AgroWave into a physical smart agriculture monitoring system.
These are proposed hardware integrations, not hardware currently required or verified as connected to the application.
Hardware	Purpose
ESP32	Microcontroller for sensor data acquisition
Arduino Uno	Alternative microcontroller for prototyping
Capacitive Soil Moisture Sensor	Measures soil moisture
DHT22	Measures temperature and humidity
Soil pH Sensor	Measures soil pH
NPK Sensor	Measures soil nutrient parameters
Relay Module	Controls external electrical loads
Water Pump	Supports automated irrigation
Power Supply	Provides electrical power
Wi-Fi Module	Provides network connectivity where required
Jumper Wires	Hardware connections
Breadboard	Circuit prototyping
Enclosure	Protects electronic components
6.3 Proposed IoT Hardware Architecture
flowchart TD
    A["Agricultural Field"]
    B["Soil Moisture Sensor"]
    C["Temperature and Humidity Sensor"]
    D["Soil pH Sensor"]
    E["NPK Sensor"]

    F["ESP32 Microcontroller"]
    G["Wi-Fi Connectivity"]
    H["Backend API"]
    I["Database"]
    J["AgroWave Web Dashboard"]

    K["Relay Module"]
    L["Water Pump"]

    A --> B
    A --> C
    A --> D
    A --> E

    B --> F
    C --> F
    D --> F
    E --> F

    F --> G
    G --> H
    H --> I
    I --> J

    F --> K
    K --> L

6.4 Proposed IoT Data Flow
Sensors collect field measurements.
ESP32 reads the sensor values.
The microcontroller processes the readings.
Data is transmitted through Wi-Fi.
A backend API receives the sensor information.
The backend validates and stores the readings.
AgroWave retrieves the data.
The dashboard displays updated field information.
---
7. 🖥️ Software Requirements
7.1 Development Environment
Software	Requirement
Operating System	Windows 10/11, Linux or macOS
Node.js	LTS version recommended
npm	Installed with Node.js
Visual Studio Code	Recommended editor
Git	Version control
Web Browser	Chrome, Edge, Firefox or Safari
Internet Connection	Required for dependency installation and deployment
7.2 Browser Compatibility
The application is intended to work with modern browsers supporting:
JavaScript ES6+.
CSS Grid and Flexbox.
Local Storage.
Modern React features.
Responsive layout support.
---
8. 📂 Project Structure
AgroWave/
│
├── app/
│   ├── api/
│   │   └── contact/
│   │       └── route.ts
│   │
│   ├── dashboard/
│   ├── field-monitor/
│   ├── land/
│   ├── weather/
│   ├── market/
│   ├── inventory/
│   ├── calendar/
│   ├── notifications/
│   │
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
│
├── components/
│   ├── Reusable UI Components
│   ├── Dashboard Components
│   ├── Chart Components
│   └── Shared Components
│
├── lib/
│   ├── store.ts
│   └── utils.ts
│
├── public/
│   └── Static Assets
│
├── .env.example
├── .gitignore
├── next.config.mjs
├── package.json
├── package-lock.json
├── postcss.config.mjs
├── tailwind.config.ts
├── tsconfig.json
└── vercel.json

Note: This is a logical overview of the project structure. Refer to the repository for the exact current file and directory names.
---
9. ⚙️ State Management
AgroWave uses Zustand for centralized client-side state management.
The primary store is defined in:
lib/store.ts

9.1 Managed State
State	Description
plots	Agricultural plot information
inventory	Farm inventory records
events	Scheduled agricultural activities
notifications	Application notifications
farmName	Farm identification
unreadCount	Unread notification count
9.2 Plot Operations
updateMoisture()
updateSensor()
setField()
irrigate()
irrigateAll()
toggleAutoIrr()
addPlot()
deletePlot()
9.3 Inventory Operations
addItem()
adjustStock()
deleteItem()
9.4 Calendar Operations
addEvent()
toggleEvent()
deleteEvent()
9.5 Notification Operations
pushNotif()
markRead()
markAllRead()
clearNotifs()
9.6 Persistence Mechanism
Zustand Persist Middleware is used to maintain supported application state across browser refreshes.
Storage key:
agrowave-v3

The persisted data is stored in browser Local Storage.
This is client-side persistence and is not equivalent to a centralized cloud database.
---
10. 🗃️ Data Models
The application represents agricultural information using structured TypeScript objects.
10.1 Plot Model
interface Plot {
  id: string;
  name: string;
  crop: string;
  size: number;
  moisture: number;
  health: number;
  temp: number;

  npk: {
    n: number;
    p: number;
    k: number;
  };

  lastWatered: string;
  autoIrr: boolean;
  phase: string;

  ph: number;
  pestRisk: "low" | "medium" | "high";
  area: string;
}

10.2 Inventory Model
interface InventoryItem {
  id: string;
  name: string;
  cat: string;
  qty: number;
  unit: string;
  minQty: number;
  cost: number;
  lastUsed: string;
}

10.3 Farm Event Model
interface FarmEvent {
  id: string;
  title: string;
  date: string;

  type:
    | "irrigation"
    | "fertilizer"
    | "pesticide"
    | "harvest"
    | "planting"
    | "other";

  plot: string;
  notes: string;
  done: boolean;
}

10.4 Notification Model
interface Notification {
  id: string;
  title: string;
  body: string;

  type:
    | "success"
    | "warning"
    | "error"
    | "info";

  time: string;
  ts: number;
  read: boolean;
}

---
11. 📊 Data Processing and Application Logic
11.1 Crop Information
The application maintains a configured crop reference dataset.
Supported crop information includes:
Crop name.
Crop category.
Reference pricing information.
MSP-related values where configured.
11.2 Moisture Classification
Soil moisture information can be categorized using configured thresholds.
The purpose is to present field readings in an understandable format.
Thresholds should be calibrated according to crop type, soil composition, sensor characteristics and local agricultural conditions before being used for actual farming decisions.
11.3 Crop Health Indicators
The platform displays configured crop health indicators.
These indicators are intended for visualization and monitoring. They should not be interpreted as the output of a validated crop disease diagnosis model.
11.4 Market Price Calculation
The current market price utility applies a small randomized variation to configured base values.
This creates changing demonstration values for the interface.
It does not retrieve live prices from an external mandi database.
11.5 Weather Data
The application contains configured forecast information.
A future weather integration can retrieve location-specific forecast data from an external weather service.
---
12. 🔗 API Documentation
12.1 Contact API
The application includes a Next.js API route for processing contact form submissions.
Endpoint
POST /api/contact

Content-Type
application/json

12.2 Request Body
{
  "name": "Farmer Name",
  "email": "farmer@example.com",
  "phone": "9876543210",
  "subject": "Agricultural Inquiry",
  "message": "I would like to know more about AgroWave."
}

Required Fields
name
email
message
Optional Fields
phone
subject
12.3 Success Response
{
  "success": true
}

When email delivery succeeds, the response may also contain an email identifier.
12.4 Error Responses
Validation Error
{
  "error": "Missing required fields"
}

Invalid JSON
{
  "error": "Invalid JSON"
}

Email Delivery Error
{
  "error": "Email delivery failed"
}

The actual route may return additional diagnostic details.
12.5 Contact Processing Workflow
User submits the contact form.
The frontend sends a POST request.
The API receives the JSON payload.
Required fields are validated.
Email configuration is checked.
If configured, Resend is used to send the email.
The API returns a success or error response.
Important: When Resend credentials or a destination address are not configured, the current endpoint can return an acknowledgement without actually delivering an email.
---
13. 🔐 Environment Configuration
Create a .env.local file in the project root.
RESEND_API_KEY=re_your_api_key
TEAM_EMAIL=your_email@example.com

Optional fallback:
HOST_EMAIL=your_email@example.com

Variable	Description
RESEND_API_KEY	Resend API authentication key
TEAM_EMAIL	Destination email address
HOST_EMAIL	Optional fallback destination
Security guidelines
Never commit .env.local to GitHub.
Never expose API keys in client-side code.
Configure environment variables in Vercel separately.
Use valid credentials for production email delivery.
---
14. ⚡ Installation and Execution
14.1 Prerequisites
Before running AgroWave, ensure that the following are installed:
Node.js (LTS recommended).
npm.
Git.
Visual Studio Code or another code editor.
14.2 Clone the Repository
git clone https://github.com/shreelaxmishabadi1-spec/AgroWave.git

14.3 Navigate to the Project
cd AgroWave

14.4 Install Dependencies
npm install

14.5 Configure Environment Variables
Create .env.local and add the required Resend configuration if email delivery is needed.
14.6 Run the Development Server
npm run dev

14.7 Open the Application
Visit:
http://localhost:3000

14.8 Production Build
npm run build

14.9 Start Production Server
npm run start

---
15. ☁️ Deployment Architecture
AgroWave is deployed using Vercel.
15.1 Deployment Workflow
flowchart LR
    DEV["Developer"]
    GIT["GitHub Repository"]
    VERCEL["Vercel"]
    INSTALL["Dependency Installation"]
    BUILD["Next.js Production Build"]
    DEPLOY["Production Deployment"]
    USER["End User"]

    DEV --> GIT
    GIT --> VERCEL
    VERCEL --> INSTALL
    INSTALL --> BUILD
    BUILD --> DEPLOY
    DEPLOY --> USER

15.2 Vercel Configuration
The repository contains a vercel.json configuration:
{
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install"
}

15.3 Production URL
Live Application: https://agro-wave-six.vercel.app
---
16. 🧪 Testing and Validation
The following testing activities are recommended for validating the application.
Test Category	Validation
UI Testing	Verify interface rendering and navigation
Responsive Testing	Verify layouts on desktop, tablet and mobile
Module Testing	Verify individual agricultural modules
State Testing	Verify Zustand state updates
Persistence Testing	Verify supported data remains after refresh
Form Testing	Validate required contact form fields
API Testing	Test valid and invalid contact requests
Inventory Testing	Verify quantity adjustments and low-stock classification
Calendar Testing	Verify event creation and completion
Build Testing	Verify production build completes successfully
Browser Testing	Verify functionality across modern browsers
16.1 Suggested API Tests
Test 1: Valid Request
Submit a request with name, email and message.
Expected result: Successful validation.
Test 2: Missing Email
Submit a request without the email field.
Expected result: Validation error.
Test 3: Invalid JSON
Send malformed JSON.
Expected result: Invalid JSON response.
Test 4: Email Configuration
Test the endpoint with and without valid Resend configuration.
Expected result: Appropriate acknowledgement or delivery response.
---
17. 🚄 Performance and Optimization
The following practices support a maintainable and responsive application:
Component-based React architecture.
Reusable interface elements.
Centralized state management.
Utility-first styling.
Optimized production builds through Next.js.
Responsive layouts.
Modular application organization.
Controlled client-side state updates.
Future optimization opportunities
Dynamic imports for larger modules.
Image optimization.
API response caching.
Server-side data fetching.
Database indexing.
Lazy loading of heavy visualizations.
Performance monitoring.
---
18. 🛡️ Security Considerations
For production use, the following measures are recommended:
Keep API keys on the server.
Validate all incoming API requests.
Sanitize user-provided content.
Apply API rate limiting.
Use secure authentication.
Implement authorization for farmer accounts.
Protect database credentials.
Use HTTPS.
Avoid exposing sensitive agricultural or personal information.
Implement appropriate backup and recovery procedures.
The current project is a demonstration application and should be extended with authentication, server-side validation and centralized data protection before handling sensitive production data.
---
19. 📋 Current Implementation Scope
The following table distinguishes existing functionality from proposed extensions.
Component	Current Status
Dashboard	Implemented
Field Monitoring Interface	Implemented
Plot Management	Implemented
Soil Parameter Display	Implemented using configured data
Irrigation Controls	Application-level functionality
Auto-Irrigation Setting	Application-level setting
Land Management Interface	Implemented
Weather Interface	Implemented using configured forecast data
Market Interface	Implemented
Market Price Variation	Simulated
MSP Reference Information	Configured reference data
Profit Calculator	Calculation functionality
Inventory Management	Implemented
Farm Calendar	Implemented
Notification Center	Implemented
Browser Persistence	Implemented using Zustand Persist
Contact API	Implemented
Resend Integration	Optional, configuration-dependent
Cloud Database	Not currently configured
Physical IoT Sensors	Not currently integrated
Physical Pump Automation	Not currently integrated
Live Weather API	Not currently verified
Live Mandi API	Not currently verified
Trained AI Crop Disease Model	Not currently integrated
---
20. 🔮 Future Scope
AgroWave can be expanded into a more comprehensive smart agriculture ecosystem.
20.1 IoT-Based Field Monitoring
ESP32-based sensor networks.
Real-time soil moisture monitoring.
Temperature and humidity monitoring.
Soil pH and NPK integration.
Wireless sensor communication.
Historical sensor readings.
20.2 Automated Irrigation
Soil moisture threshold detection.
Relay-controlled pump operation.
Automatic irrigation scheduling.
Water usage monitoring.
Irrigation history.
20.3 AI-Based Crop Intelligence
Image-based plant disease identification.
Crop health classification.
Pest detection.
Crop recommendation.
Yield estimation.
AI-assisted agricultural advisories.
20.4 Live Agricultural Data
Real-time weather API integration.
Government mandi data integration.
Location-specific market prices.
Rainfall alerts.
Seasonal agricultural information.
20.5 Cloud Backend
PostgreSQL or MongoDB integration.
Farmer registration and authentication.
Multi-farm management.
Historical data storage.
Cloud synchronization.
Role-based access control.
20.6 Additional Enhancements
Multilingual support.
Kannada and regional language interface.
Mobile application.
Advanced analytics.
Exportable farm reports.
Agricultural expense tracking.
Crop lifecycle management.
---
21. ✨ Advantages
Centralized agricultural information management.
Modular and maintainable architecture.
Easy-to-understand dashboard.
Multiple agricultural management modules.
Browser-based accessibility.
Responsive user interface.
Centralized client-side state management.
Expandable architecture for IoT integration.
Foundation for future AI-based agricultural features.
---
22. ⚠️ Limitations
Current agricultural readings are configured or simulated.
Weather forecasts are not verified live external data.
Market prices are not retrieved from a live government mandi API.
Physical sensors are not connected.
Irrigation controls do not currently operate a physical pump.
Application state is stored locally rather than in a centralized database.
Crop health indicators are not generated by a validated AI diagnosis model.
Multi-user authentication is not currently configured.
---
23. 🎯 Conclusion
AgroWave demonstrates how modern web technologies can be applied to agricultural information management.
By combining field monitoring, land management, weather information, market intelligence, inventory management and farm scheduling within one platform, the project provides a unified environment for organizing agricultural activities.
Its modular architecture, centralized state management and browser-based deployment provide a foundation for further development.
Future integrations involving IoT sensors, automated irrigation, cloud databases, live agricultural APIs and artificial intelligence can extend AgroWave into a more comprehensive smart agriculture ecosystem.
AgroWave aims to make agricultural information more accessible, organized and actionable through technology.
---
24. 📌 Project Information
Attribute	Details
Project Name	AgroWave
Project Domain	Smart Agriculture
Project Type	Web-Based Application
Frontend Framework	Next.js
UI Library	React
Programming Language	TypeScript
Styling Framework	Tailwind CSS
State Management	Zustand
Visualization	Recharts
Backend	Next.js API Routes
Email Integration	Resend
Deployment Platform	Vercel
Repository Hosting	GitHub
GitHub Repository:
https://github.com/shreelaxmishabadi1-spec/AgroWave
Live Application:
https://agro-wave-six.vercel.app
---
<p align="center">
  <strong>🌱 AgroWave</strong>
  <br/>
  <strong>Farm Smarter. Manage Better. Grow Together.</strong>
  <br/>
  <sub>Intelligent Technology for Smarter Agriculture.</sub>
</p>
