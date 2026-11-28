
🌱 AgroWave

Smart Agriculture Intelligence & Farm Management Platform

Intelligent Technology for Smarter Agriculture

A centralized digital platform for agricultural monitoring, farm management, weather intelligence, market insights and data-driven decision support.

""Next.js" (https://img.shields.io/badge/Next.js-14-black?logo=next.js)" (https://nextjs.org/)
""React" (https://img.shields.io/badge/React-18-61DAFB?logo=react)" (https://react.dev/)
""TypeScript" (https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)" (https://www.typescriptlang.org/)
""Tailwind CSS" (https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss)" (https://tailwindcss.com/)
""Vercel" (https://img.shields.io/badge/Deployment-Vercel-black?logo=vercel)" (https://vercel.com/)

Live Demo: "https://agro-wave-six.vercel.app" (https://agro-wave-six.vercel.app)

GitHub Repository: "https://github.com/shreelaxmishabadi1-spec/AgroWave" (https://github.com/shreelaxmishabadi1-spec/AgroWave)

---

TABLE OF CONTENTS

No.| Section| No.| Section
01| "Project Overview" (#1-project-overview)| 13| "Environment Configuration" (#13-environment-configuration)
02| "Key Features" (#2-key-features)| 14| "Installation and Execution" (#14-installation-and-execution)
03| "Application Modules" (#3-application-modules)| 15| "Deployment Architecture" (#15-deployment-architecture)
04| "System Architecture" (#4-system-architecture)| 16| "Testing and Validation" (#16-testing-and-validation)
05| "Technology Stack" (#5-technology-stack)| 17| "Performance and Optimization" (#17-performance-and-optimization)
06| "Hardware Requirements" (#6-hardware-requirements)| 18| "Security Considerations" (#18-security-considerations)
07| "Software Requirements" (#7-software-requirements)| 19| "Implementation Scope" (#19-current-implementation-scope)
08| "Project Structure" (#8-project-structure)| 20| "Future Scope" (#20-future-scope)
09| "State Management" (#9-state-management)| 21| "Advantages" (#21-advantages)
10| "Data Models" (#10-data-models)| 22| "Limitations" (#22-limitations)
11| "Data Processing" (#11-data-processing-and-application-logic)| 23| "Conclusion" (#23-conclusion)
12| "API Documentation" (#12-api-documentation)| 24| "Project Information" (#24-project-information)

---

1. PROJECT OVERVIEW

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

2. KEY FEATURES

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

3. APPLICATION MODULES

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

4. SYSTEM ARCHITECTURE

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

5. TECHNOLOGY STACK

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

6. HARDWARE REQUIREMENTS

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
NPK Sensor| Measures soil nutrient parameters
Relay Module| Controls external electrical loads
Water Pump| Supports automated irrigation
Power Supply| Provid
