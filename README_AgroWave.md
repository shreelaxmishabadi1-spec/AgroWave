# 🌾 AgroWave — Smart Farming & Farm Management Platform

<p align="center">
  <strong>A centralized digital workspace for monitoring farm plots, organizing farm operations, and exploring agricultural information.</strong>
</p>

<p align="center">
  <a href="https://agro-wave-six.vercel.app">Live Demo</a> ·
  <a href="https://github.com/shreelaxmishabadi1-spec/AgroWave">Source Code</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-14.2.5-black?logo=next.js" alt="Next.js 14" />
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react" alt="React 18" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?logo=tailwindcss" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Deployment-Vercel-black?logo=vercel" alt="Vercel" />
</p>

---

## Contents

- [1. Project Overview](#1-project-overview)
- [2. Problem Statement](#2-problem-statement)
- [3. Objectives](#3-objectives)
- [4. Users and Use Cases](#4-users-and-use-cases)
- [5. Features and Modules](#5-features-and-modules)
- [6. Technology Stack](#6-technology-stack)
- [7. System Design](#7-system-design)
- [8. System Architecture](#8-system-architecture)
- [9. Application Workflow](#9-application-workflow)
- [10. Module-Level Workflows](#10-module-level-workflows)
- [11. State Management and Data Design](#11-state-management-and-data-design)
- [12. API and Email Workflow](#12-api-and-email-workflow)
- [13. Repository Structure](#13-repository-structure)
- [14. Installation and Local Setup](#14-installation-and-local-setup)
- [15. Environment Variables](#15-environment-variables)
- [16. Deployment](#16-deployment)
- [17. Security and Reliability Notes](#17-security-and-reliability-notes)
- [18. Current Scope and Limitations](#18-current-scope-and-limitations)
- [19. Future Enhancements](#19-future-enhancements)
- [20. Troubleshooting](#20-troubleshooting)
- [21. Contributing](#21-contributing)
- [22. License](#22-license)

---

## 1. Project Overview

**AgroWave** is a web-based smart farming dashboard intended to bring several everyday farm-management activities into one interface. It combines plot monitoring, land visualization, weather information, crop-market information, farm scheduling, inventory tracking, notifications, and basic farm analytics.

The application is designed around an Indian farming context. Its sample crop catalogue includes wheat, rice, maize, soybean, cotton, onion, tomato, and potato. Market values are displayed in Indian rupees and crop quantities use quintal (`qtl`) in the sample data.

The public website presents AgroWave as an intelligent farm platform. The source implementation currently available in this repository is primarily a **client-side demonstration/prototype**: much of the agricultural information is predefined or generated in the browser, and user-managed data is persisted using Zustand's browser-storage persistence. It should therefore be understood as a functional demonstration of a smart-farming interface rather than a production-connected agricultural telemetry system.

### Project links

| Resource | Link |
|---|---|
| Live application | https://agro-wave-six.vercel.app |
| GitHub repository | https://github.com/shreelaxmishabadi1-spec/AgroWave |
| Deployment platform | Vercel |

## 2. Problem Statement

Farm operations involve many separate activities: checking field conditions, planning irrigation, reviewing weather, comparing crop prices, tracking farm supplies, and remembering important dates. When this information is scattered across notebooks, spreadsheets, and unrelated services, it becomes harder to get a consolidated view of the farm.

AgroWave demonstrates a centralized interface to help users:

- View multiple farm plots and their sample condition indicators.
- Identify plots that may need attention based on displayed moisture or health values.
- Review weather and market information in one place.
- Organize recurring and upcoming farm tasks.
- Track stock quantities and minimum-stock thresholds.
- Review notifications and basic crop economics.

## 3. Objectives

1. Build a responsive, browser-based smart-farming dashboard.
2. Present plot-level agricultural indicators in a readable format.
3. Provide a land-view interface for comparing plots.
4. Organize weather, crop-market, and advisory information.
5. Provide a farm calendar for operational planning.
6. Track seeds, fertilizers, pesticides, fuel, and tools.
7. Provide notification interactions for important events.
8. Demonstrate shared state management and persistence in a React application.
9. Provide an email-enabled contact workflow through a server-side API route.

## 4. Users and Use Cases

| User | Example use case |
|---|---|
| Farmer / farm owner | Review plot condition indicators and upcoming work. |
| Farm manager | Update plot information, organize tasks, and monitor supplies. |
| Student / evaluator | Explore a modular example of a smart-agriculture dashboard. |

The current repository does not show a complete role-based authentication or multi-user authorization system. The above roles describe intended usage, not separate secured account types.

## 5. Features and Modules

### 5.1 Farm dashboard

The dashboard acts as the overview screen. It brings together summary cards, plot information, farm-health indicators, alerts, and navigation to the detailed modules. The landing page also contains a product introduction, feature highlights, platform guide, benefits, market information, and calls to action.

### 5.2 Field monitoring

The field-monitoring concept presents plot-level values such as:

- Soil moisture percentage.
- Crop/field health indicator.
- Temperature.
- Soil pH.
- Nitrogen (N), phosphorus (P), and potassium (K) values.
- Crop, plot size, growth phase, and pest-risk label.
- Last-watered information and an auto-irrigation toggle.

The repository's sample plot model and initial records are defined in `lib/utils.ts`. These values are demonstration records, not readings from connected field sensors.

### 5.3 Land view

The land module provides a map-like or plot-grid representation to compare farm plots. Its intended interaction includes selecting a plot, viewing its values, and interpreting status using moisture/health thresholds. It is a visualization within the web application; it is not evidence of a live satellite/GIS feed or a physical field map integration.

### 5.4 Weather intelligence

The weather area presents a seven-day forecast-style view, including temperature, rainfall probability, wind, humidity, and advisory content. The checked source data includes a predefined `FORECAST` array and generated hourly sample values. The current implementation does not demonstrate a connected meteorological API or a trained weather-prediction model.

### 5.5 Market intelligence

The market area is designed to display crop prices, compare mandi rates, show price trends, and help users estimate farm economics. The crop catalogue includes base and MSP reference values. In `lib/utils.ts`, `getLivePrices()` applies a small random drift to each crop's base value; this is simulated variation, not a live market-price feed.

The market module also describes a profit/loss calculator. Its purpose is to compare estimated revenue with input costs such as seed, fertilizer, labour, irrigation, pest management, and other expenses. Outputs should be treated as estimates based on entered/sample assumptions.

### 5.6 Pest early-warning interface

The product interface describes pest-risk indicators and early-warning/advisory functionality. The checked repository code includes sample pest-risk labels and sample notification content. No trained pest-classification model or image-inference pipeline was verified in the repository files inspected for this README. Do not interpret the demonstration alerts as a verified diagnosis.

### 5.7 Inventory management

The inventory module supports the farm-supply tracking concept. Sample inventory records contain:

- Item name and category.
- Quantity and unit.
- Minimum quantity threshold.
- Unit cost and last-used information.

The Zustand store exposes operations to add/delete items and adjust stock quantities. Low-stock status can be derived by comparing quantity with the configured minimum quantity.

### 5.8 Farm activity calendar

The calendar organizes farm work such as irrigation, fertilizer application, pesticide spraying, planting, harvesting, and other activities. Event records include a title, date, type, associated plot, notes, and completion status. Users can add, toggle completion, and delete events through the shared store.

### 5.9 Notifications

The notification module maintains a list of informational, success, warning, and error-style messages. Store operations support adding notifications, marking one or all as read, and clearing the list. The sample alerts are seeded demonstration content; they are not generated from verified sensor or market events.

### 5.10 Contact form

The contact form submits user details to a Next.js route at `POST /api/contact`. The route validates required fields and can send an email through Resend when valid server-side configuration is present. If email configuration is absent, the current route acknowledges the request locally with a success response and logs limited submission metadata; that fallback does not mean an email was delivered.

## 6. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Web framework | Next.js 14.2.5 | Application framework, routing, server API route, production build |
| UI library | React 18 | Component-based user interface |
| Language | TypeScript 5 | Typed application code and data models |
| Styling | Tailwind CSS 3 | Utility-first styling |
| UI animation | Framer Motion 11 | Interface transitions and motion |
| Icons | Lucide React | Interface iconography |
| Charts | Recharts 2 | Data visualization components |
| State management | Zustand 4 | Shared application state and actions |
| Persistence | Zustand `persist` middleware | Browser-side persistence for the store |
| Utility libraries | `clsx`, `tailwind-merge` | Conditional class composition and class merging |
| Date utilities | `date-fns` | Date-related helpers |
| Email delivery | Resend 6 | Optional contact-form email delivery |
| Hosting | Vercel | Deployment and hosting |

The versions above are based on the repository's `package.json` at the time this documentation was prepared.

## 7. System Design

AgroWave follows a modular Next.js application design. It is not currently structured as a separate React frontend plus an independent REST backend and database. The browser renders the Next.js/React application, client-side modules use shared Zustand state, and a small server-side API route handles the contact-form email operation.

### 7.1 Design principles

- **Modularity:** separate pages and reusable components represent different farm functions.
- **Shared state:** common plot, inventory, event, and notification data is managed through one Zustand store.
- **Persistence:** the store uses Zustand's `persist` middleware with the storage key `agrowave-v3`.
- **Server-side secret handling:** Resend credentials are read from server environment variables in the API route, rather than being required in browser code.
- **Progressive extensibility:** sample data sources can later be replaced by real APIs, sensors, and a database.

### 7.2 Logical layers

| Layer | Main responsibility | Current implementation |
|---|---|---|
| Presentation | Pages, navigation, cards, forms, charts | Next.js pages and React components |
| Application | Farm operations and module interactions | Page/component logic and store actions |
| State | Shared plot, inventory, calendar, notification state | Zustand store |
| Persistence | Retain supported state after refresh | Browser storage through Zustand persist |
| Demonstration data | Sample plots, crops, weather, prices, alerts | `lib/utils.ts` and module-level data |
| Server/API | Contact submission and email dispatch | `app/api/contact/route.ts` |
| External service | Email transport | Resend API, when configured |
| Hosting | Serve the built application and API route | Vercel |

## 8. System Architecture

### 8.1 High-level architecture diagram

```mermaid
flowchart TB
    U[Farmer / Visitor / Farm Manager]
    B[Web Browser]
    V[Vercel Hosting]
    N[Next.js 14 Application]
    R[React UI Components]
    P[Application Pages and Modules]
    Z[Zustand Shared Store]
    LS[(Browser Local Storage)]
    D[Sample Agricultural Data]
    C[Charts and Visualizations]
    API[Next.js API Route<br/>POST /api/contact]
    VAL[Request Validation]
    ENV[Server Environment Variables]
    RESEND[Resend Email API]
    INBOX[Configured Recipient Inbox]

    U --> B --> V --> N
    N --> R --> P
    P <--> Z
    Z <--> LS
    P --> D
    P --> C
    P --> API
    API --> VAL
    VAL --> ENV
    ENV --> RESEND
    RESEND --> INBOX
```

### 8.2 Client-side state architecture

```mermaid
flowchart TD
    subgraph UI[React User Interface]
      DASH[Dashboard]
      FIELD[Field Monitor]
      LAND[Land View]
      INV[Inventory]
      CAL[Calendar]
      NOTIF[Notifications]
      MARKET[Market]
      WEATHER[Weather]
    end

    subgraph STORE[Zustand Store: useStore]
      PLOTS[plots]
      ITEMS[inventory]
      EVENTS[events]
      ALERTS[notifications]
      FARM[farmName]
      ACTIONS[Store Actions]
    end

    STORAGE[(Local Storage<br/>agrowave-v3)]
    DATA[Sample Constants<br/>lib/utils.ts]

    DASH <--> STORE
    FIELD <--> STORE
    LAND <--> STORE
    INV <--> STORE
    CAL <--> STORE
    NOTIF <--> STORE
    MARKET --> DATA
    WEATHER --> DATA
    STORE <--> STORAGE
    ACTIONS --> PLOTS
    ACTIONS --> ITEMS
    ACTIONS --> EVENTS
    ACTIONS --> ALERTS
```

### 8.3 Contact-service architecture

```mermaid
flowchart TD
    A[User fills contact form] --> B[Browser sends POST request]
    B --> C[/api/contact]
    C --> D{Valid JSON?}
    D -- No --> E[400 Invalid JSON]
    D -- Yes --> F{Required name, email and message present?}
    F -- No --> G[400 Missing required fields]
    F -- Yes --> H{Valid Resend key and recipient configured?}
    H -- No --> I[Log local acknowledgement]
    I --> J[Return success acknowledgement]
    H -- Yes --> K[Build email payload]
    K --> L[Call Resend API]
    L --> M{Provider accepted request?}
    M -- Yes --> N[Return success and provider ID]
    M -- No --> O[Return 500 delivery error]
```

### 8.4 Deployment architecture

```mermaid
flowchart LR
    DEV[Developer] --> GIT[GitHub Repository]
    GIT --> VER[ Vercel Project ]
    VER --> BUILD[npm install + next build]
    BUILD --> HOST[Hosted Next.js Application]
    HOST --> VIS[User Browser]
    HOST --> ROUTE[Server API Route]
    ROUTE --> MAIL[Resend]
```

A push-to-deploy workflow depends on the GitHub repository being connected to the Vercel project and the deployment settings being enabled. The repository includes a `vercel.json` specifying the Next.js framework and npm build/install commands.

## 9. Application Workflow

### 9.1 General user workflow

```mermaid
flowchart TD
    START([Start]) --> OPEN[Open AgroWave URL]
    OPEN --> LOAD[Next.js loads application]
    LOAD --> HOME[Landing page and navigation]
    HOME --> CHOOSE{Choose a module}
    CHOOSE --> DASH[Dashboard overview]
    CHOOSE --> FIELD[Inspect field / plot]
    CHOOSE --> WEATHER[Review weather view]
    CHOOSE --> MARKET[Review crop market view]
    CHOOSE --> INVENTORY[Manage inventory]
    CHOOSE --> CALENDAR[Manage farm calendar]
    CHOOSE --> LAND[Open land view]
    DASH --> STATE[Read or update application state]
    FIELD --> STATE
    INVENTORY --> STATE
    CALENDAR --> STATE
    LAND --> STATE
    STATE --> PERSIST[Persist supported store state]
    WEATHER --> END([Continue using platform])
    MARKET --> END
    PERSIST --> END
```

### 9.2 Data lifecycle

1. The application initializes with default/sample data imported from the data utility module.
2. React components read the relevant data and render cards, tables, indicators, or charts.
3. When a supported user action occurs, a Zustand action updates the corresponding state collection.
4. Components subscribed to the changed state re-render.
5. Zustand persistence writes the configured store state to browser storage.
6. On a later visit or refresh in the same browser profile, the persisted state can be rehydrated.

## 10. Module-Level Workflows

### 10.1 Plot update and irrigation workflow

```mermaid
flowchart TD
    A[Open a plot] --> B[View moisture, health and sensor fields]
    B --> C{Choose action}
    C --> D[Edit plot/sensor value]
    C --> E[Trigger irrigation]
    C --> F[Toggle auto-irrigation setting]
    D --> G[Zustand updates selected plot]
    E --> H[Increase sample moisture value]
    H --> I[Create irrigation notification]
    F --> J[Update autoIrr flag]
    G --> K[Persist store]
    I --> K
    J --> K
```

The current `irrigate` action increases the selected plot's sample moisture by 18 points (capped at 92), updates its last-watered label, adjusts its displayed health value, and pushes a success notification. `irrigateAll` increases each plot's sample moisture by 14 points (also capped at 92) and creates a notification. These are state simulations; they do not activate a pump or communicate with irrigation hardware.

### 10.2 Inventory workflow

```mermaid
flowchart TD
    A[Open Inventory] --> B[Read inventory list]
    B --> C{User action}
    C --> D[Add new item]
    C --> E[Increase or decrease stock]
    C --> F[Delete item]
    D --> G[addItem]
    E --> H[adjustStock]
    F --> I[deleteItem]
    G --> J[Update Zustand state]
    H --> J
    I --> J
    J --> K[Re-render inventory]
    K --> L[Persist state]
    K --> M[Compare qty with minQty for low-stock display]
```

### 10.3 Calendar workflow

```mermaid
flowchart TD
    A[Open Calendar] --> B[View saved farm events]
    B --> C{User action}
    C --> D[Create event]
    C --> E[Mark event complete/incomplete]
    C --> F[Delete event]
    D --> G[addEvent]
    E --> H[toggleEvent]
    F --> I[deleteEvent]
    G --> J[Update events state]
    H --> J
    I --> J
    J --> K[Refresh calendar view]
    K --> L[Persist state]
```

### 10.4 Notification workflow

```mermaid
flowchart TD
    A[Notification generated or seeded] --> B[Add to notification state]
    B --> C[Display notification list and unread count]
    C --> D{User action}
    D --> E[Mark one as read]
    D --> F[Mark all as read]
    D --> G[Clear notifications]
    E --> H[Update read flag]
    F --> I[Set all read flags]
    G --> J[Empty notification collection]
    H --> K[Persist state]
    I --> K
    J --> K
```

### 10.5 Market calculation concept

```mermaid
flowchart TD
    A[Select crop] --> B[Enter cultivated area]
    B --> C[Enter expected yield]
    C --> D[Review price assumption]
    D --> E[Enter or review input costs]
    E --> F[Estimate gross revenue]
    F --> G[Calculate total costs]
    G --> H[Net estimate = revenue - costs]
    H --> I[Display estimated profit or loss]
```

The result is only as reliable as the entered assumptions and price data. In the current prototype, crop price values are sample/simulated values, not guaranteed current mandi prices.

## 11. State Management and Data Design

### 11.1 Zustand store

The shared store is implemented in `lib/store.ts` and exported as `useStore`. It uses Zustand's `create` function and the `persist` middleware.

| State property | Purpose |
|---|---|
| `plots` | Farm plot records and their sample condition values |
| `inventory` | Farm supply and stock records |
| `events` | Calendar tasks and completion state |
| `notifications` | Notification records and read state |
| `farmName` | Current farm display name |
| `unreadCount` | Derived count of unread notifications |

### 11.2 Store actions

| Domain | Actions | Purpose |
|---|---|---|
| Plots | `updateMoisture`, `updateSensor`, `setField` | Update plot measurements or fields |
| Irrigation simulation | `irrigate`, `irrigateAll`, `toggleAutoIrr` | Simulate irrigation and update plot flags |
| Plot management | `addPlot`, `deletePlot` | Add or remove plot records |
| Inventory | `addItem`, `adjustStock`, `deleteItem` | Manage stock records |
| Calendar | `addEvent`, `toggleEvent`, `deleteEvent` | Manage scheduled farm activities |
| Notifications | `pushNotif`, `markRead`, `markAllRead`, `clearNotifs` | Manage alert records |
| Farm profile | `setFarmName` | Change the farm display name |

### 11.3 Main data models

**Plot**

| Field | Meaning |
|---|---|
| `id`, `name` | Plot identifier and display name |
| `crop`, `size`, `area` | Crop, plot size, and grouping/area label |
| `moisture`, `health`, `temp`, `ph` | Sample soil/field indicators |
| `npk` | Nested nitrogen, phosphorus, and potassium values |
| `lastWatered`, `autoIrr` | Watering label and auto-irrigation setting |
| `phase`, `pestRisk` | Crop growth phase and sample pest-risk category |

**InventoryItem**

`id`, `name`, `cat`, `qty`, `unit`, `minQty`, `cost`, and `lastUsed` describe an inventory item and its stock information.

**FarmEvent**

`id`, `title`, `date`, `type`, `plot`, `notes`, and `done` describe a scheduled activity and its completion state.

**Notification**

`id`, `title`, `body`, `type`, `time`, `ts`, and `read` describe a notification and its read status.

### 11.4 Persistence behaviour

The store is configured with the persistence name `agrowave-v3`. The persistence middleware stores the Zustand state in browser storage. This is browser/profile-specific persistence, not a cloud database: data is not automatically synchronized between devices or different users.

## 12. API and Email Workflow

### Endpoint

| Property | Value |
|---|---|
| Method | `POST` |
| Path | `/api/contact` |
| Implementation | `app/api/contact/route.ts` |
| Content type | JSON |

### Request body

```json
{
  "name": "Example User",
  "email": "user@example.com",
  "phone": "Optional phone number",
  "subject": "General inquiry",
  "message": "Hello AgroWave team"
}
```

`name`, `email`, and `message` are required by the route. `phone` and `subject` are optional.

### Response behaviour

- Invalid JSON: HTTP `400` with an `Invalid JSON` error.
- Missing required fields: HTTP `400` with a validation error.
- No usable Resend key or recipient configured: HTTP `200` success acknowledgement after local logging; no email is sent.
- Resend accepts the email: HTTP `200` with success and the provider message ID.
- Resend rejects the request or a network error occurs: HTTP `500` with an error response.

### Email provider

The route uses the Resend API endpoint `https://api.resend.com/emails`. It reads `RESEND_API_KEY` and `TEAM_EMAIL` (with `HOST_EMAIL` as a fallback recipient variable) from the server environment. It uses Resend's pre-verified onboarding sender in the current code and sets the submitted email as reply-to.

## 13. Repository Structure

The following is a logical view of the repository's main structure. Some individual route/component filenames may change as the project evolves.

```text
AgroWave/
├── app/
│   ├── api/
│   │   └── contact/
│   │       └── route.ts          # Contact API and Resend integration
│   ├── page.tsx                  # Landing page and platform guide
│   ├── layout.tsx                # Root application layout (if present)
│   └── ...                       # Next.js route pages and global styles
│
├── components/
│   ├── Card.tsx                  # Reusable card component
│   ├── PriceTicker.tsx            # Crop price ticker
│   ├── StatCounter.tsx            # Animated statistic component
│   └── ...                       # Shared navigation and UI components
│
├── lib/
│   ├── store.ts                  # Zustand store and state actions
│   └── utils.ts                  # Crop, plot, inventory, event and sample data
│
├── public/                       # Static assets (if present)
├── .env.example                  # Example server environment variables
├── .gitignore
├── LICENSE
├── next.config.mjs               # Next.js configuration
├── package.json                  # Scripts and dependencies
├── package-lock.json             # Locked dependency tree
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json
├── vercel.json                   # Vercel build configuration
└── README.md
```

## 14. Installation and Local Setup

### Prerequisites

- Node.js compatible with Next.js 14 (Node.js 18.17 or later is a suitable baseline).
- npm (included with Node.js installations).
- Git.
- A code editor such as Visual Studio Code.
- Resend account/API key only if you want the contact form to deliver email during local development.

### Step 1 — Clone the repository

```bash
git clone https://github.com/shreelaxmishabadi1-spec/AgroWave.git
cd AgroWave
```

### Step 2 — Install dependencies

```bash
npm install
```

### Step 3 — Configure environment variables

Create a local `.env.local` file in the project root and add the values described in [Environment Variables](#15-environment-variables). Do not commit `.env.local` or real API keys.

### Step 4 — Start the development server

```bash
npm run dev
```

### Step 5 — Open the application

Visit:

```text
http://localhost:3000
```

### Production build

```bash
npm run build
npm run start
```

The production server starts after a successful build. The repository also defines `npm run lint`; if the installed Next.js version or lint configuration reports that the legacy `next lint` command is unavailable, run the project's configured ESLint command or update the script for the installed toolchain.

## 15. Environment Variables

The repository's `.env.example` documents the following variables:

| Variable | Required for | Description |
|---|---|---|
| `RESEND_API_KEY` | Actual email delivery | Resend API key; keep server-side only |
| `TEAM_EMAIL` | Actual email delivery | Recipient inbox for contact submissions |
| `HOST_EMAIL` | Optional fallback | Alternate recipient fallback read by the API route |
| `RESEND_FROM` | Not currently required | Documented as optional; current route uses a fixed Resend onboarding sender |

Example `.env.local`:

```env
RESEND_API_KEY=re_your_real_api_key
TEAM_EMAIL=your-inbox@example.com
```

**Important:** Replace the example values with your own credentials. Never publish real secrets in GitHub, screenshots, frontend variables, or README files. The `NEXT_PUBLIC_` prefix should not be used for private API keys.

## 16. Deployment

AgroWave is deployed at [agro-wave-six.vercel.app](https://agro-wave-six.vercel.app). The repository contains a `vercel.json` configured with:

- Framework: `nextjs`
- Install command: `npm install`
- Build command: `npm run build`
- Development command: `npm run dev`

### Deploy using Vercel

1. Push the project to GitHub.
2. Sign in to Vercel and import the AgroWave repository.
3. Confirm the framework is detected as Next.js.
4. Keep the install and build commands aligned with `vercel.json`.
5. Add `RESEND_API_KEY` and `TEAM_EMAIL` in Vercel Project Settings → Environment Variables if email delivery is required.
6. Deploy the project.
7. Open the generated deployment URL and test the main routes and contact form.
8. For future updates, push commits to the connected branch and verify the resulting deployment.

## 17. Security and Reliability Notes

- Keep Resend credentials in server-side environment variables.
- Do not trust client-provided values for financial, inventory, or farm-management decisions in a production system.
- The contact route should be enhanced with robust email validation, rate limiting, abuse protection, and safe HTML escaping for every interpolated field before public production use.
- Browser local storage is not a secure or shared database and can be cleared or modified by the user.
- Demonstration soil readings, market prices, forecasts, and pest alerts must not be used as the sole basis for real agricultural decisions.
- A production system should include authenticated access, server-side authorization, input validation, audit logs, backups, and database persistence.

## 18. Current Scope and Limitations

The following distinctions are important when presenting or evaluating the project:

| Area | Current repository evidence / limitation |
|---|---|
| Soil monitoring | Sample plot/sensor values are present; no physical sensor integration was verified. |
| Irrigation | UI/store actions simulate changes to moisture values; no pump or controller integration was verified. |
| Weather | A predefined forecast array is present; a live weather API connection was not verified. |
| Market prices | Crop base values and random drift are used; a live mandi/APMC feed was not verified. |
| Pest intelligence | Sample risk labels and alerts are present; a trained pest-detection model was not verified. |
| Data persistence | Zustand persist uses browser storage; no shared server database was verified. |
| User accounts | A full authentication and multi-user authorization flow was not verified. |
| Notifications | Sample and application-generated local notifications are present; no push-notification provider was verified. |
| Analytics | The interface includes charts and estimates; outputs depend on available sample/entered data. |
| Email | Resend delivery is conditional on correct server environment variables and provider acceptance. |

These limitations do not prevent the project from demonstrating interface design, modular frontend development, state management, browser persistence, and a server-side email integration. They define what would need to be implemented before using the platform as a real farm operations system.

## 19. Future Enhancements

1. **IoT integration:** Connect soil-moisture, temperature, pH, and NPK sensors through a secure device gateway.
2. **Real weather service:** Integrate a reliable weather API with location-aware forecasts and clear source timestamps.
3. **Live mandi data:** Connect verified market/APMC price feeds and show market, date, unit, and source for every price.
4. **Crop disease assistance:** Add a validated image-classification model, confidence scores, and expert-reviewed recommendations.
5. **Database:** Introduce PostgreSQL, MySQL, or MongoDB for centralized, durable data storage.
6. **Authentication:** Add secure login, role-based permissions, and farm-level access control.
7. **Automated irrigation:** Connect supported hardware with safety checks, manual override, and operation logs.
8. **Notifications:** Add email, SMS, or push notifications with user preferences and delivery tracking.
9. **Geospatial mapping:** Integrate plot coordinates and map layers using a suitable mapping provider.
10. **Reporting:** Export plot histories, inventory reports, crop budgets, and season summaries.
11. **Testing and observability:** Add unit, integration, and end-to-end tests plus structured server logging and monitoring.
12. **Localization:** Add regional languages and accessible farmer-focused interaction patterns.

## 20. Troubleshooting

| Issue | Suggested action |
|---|---|
| `npm install` fails | Check Node/npm versions, network access, and package-lock consistency. |
| Port 3000 is already in use | Stop the other process or run Next.js on another port, for example `npm run dev -- -p 3001`. |
| Contact form acknowledges but no email arrives | Check `RESEND_API_KEY`, `TEAM_EMAIL`, Vercel environment scope, provider logs, and deployment redeploy status. |
| Contact API returns 400 | Ensure the request is valid JSON and includes `name`, `email`, and `message`. |
| Local changes disappear or differ across browsers | Remember that Zustand persistence is browser-local and not synchronized to a cloud database. |
| Production build fails | Run `npm run build` locally and resolve TypeScript, lint, or dependency errors shown in the build output. |

## 21. Contributing

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Make focused changes and test them locally.
4. Commit with a descriptive message.
5. Push the branch and open a pull request with a clear explanation and screenshots where useful.

## 22. License

The repository includes a `LICENSE` file. Refer to that file for the exact license terms before redistributing or reusing the project.

---

<p align="center">
  <strong>AgroWave — Bringing farm information and everyday farm management into one digital workspace. 🌱</strong>
</p>
