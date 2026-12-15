# HYDROVORA
### Smarter Water. Smarter Solutions.

**An intelligent brine management and collection coordination platform.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=for-the-badge&logo=vercel)](https://hydrova-three.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Database-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)

---

## 🌊 Overview

HYDROVORA is a software-based brine management network designed to improve how agricultural desalination brine is reported, coordinated, collected, and documented.

Desalination and water treatment processes generate concentrated brine streams. Managing these streams responsibly is important for protecting receiving environments and supporting sustainable water management.

HYDROVORA explores a coordinated digital approach by connecting brine sources and collection providers through a centralized platform.

It combines brine estimation, explainable compatibility matching, collection tracking, disposal evidence documentation, and administrative oversight.

## 🌍 The Environmental Challenge

Desalination plays an important role in addressing freshwater scarcity, particularly in water-stressed regions. However, it also generates concentrated brine that requires appropriate handling and disposal.

When brine is discharged without suitable management, it can:

- Increase salinity in receiving marine or coastal waters.
- Change local water temperature and water chemistry.
- Introduce residual treatment chemicals and other substances into receiving environments.
- Create localized stress for marine organisms and ecosystems.

The severity of these impacts depends on brine composition, discharge conditions, receiving-water characteristics, and disposal methods.

These challenges highlight the importance of responsible brine management, appropriate treatment, environmental monitoring, and documented disposal practices.

**The opportunity:** Improve coordination and visibility between brine sources and collection providers through a connected digital management system.

## 💡 The HYDROVORA Solution

HYDROVORA introduces an intelligent coordination platform that helps organize the brine collection process.

Instead of treating every brine source as an isolated operation, the platform identifies potentially compatible collection opportunities based on operational criteria.

Its objective is to support:

- Better visibility into reported brine volumes.
- More organized coordination between farms and providers.
- Explainable collection compatibility suggestions.
- Tracking of collection progress.
- Structured disposal evidence records.
- More transparent operational reporting.

HYDROVORA is a coordination and documentation prototype. It does not physically treat brine, authorize disposal, or independently verify environmental outcomes.

## 🎯 Sustainable Development Goals (SDGs)

HYDROVORA aligns conceptually with three United Nations Sustainable Development Goals.

### SDG 6 — Clean Water and Sanitation

**Relevant Target: 6.3 — Improve water quality**

Target 6.3 focuses on reducing pollution, minimizing the release of hazardous materials, and increasing safe treatment and reuse.

HYDROVORA supports this objective conceptually through improved brine collection coordination, volume tracking, and disposal documentation.

### SDG 12 — Responsible Consumption and Production

**Relevant Target: 12.2 — Sustainable management and efficient use of natural resources**

HYDROVORA explores more organized management of desalination by-products and creates a foundation for future resource-recovery and circular-economy integrations.

### SDG 14 — Life Below Water

**Relevant Target: 14.1 — Reduce marine pollution**

By supporting better coordination and documentation of brine management activities, HYDROVORA addresses an operational challenge associated with responsible marine and coastal pollution management.

**Important:** SDG alignment describes the project's intended contribution. It does not mean HYDROVORA has achieved or independently measured progress toward these targets.

Official references:
- [UN SDG 6 — Clean Water and Sanitation](https://sdgs.un.org/goals/goal6)
- [UN SDG 12 — Responsible Consumption and Production](https://sdgs.un.org/goals/goal12)
- [UN SDG 14 — Life Below Water](https://sdgs.un.org/goals/goal14)

## ⚙️ How It Works

1. **Brine Estimation:** Farms enter feedwater volume and recovery rate to estimate the resulting brine volume.
2. **Collection Request:** Farms submit collection requests with stream profiles and availability windows.
3. **Intelligent Matching:** The matching engine identifies potentially compatible requests based on location, profile, time, and provider capacity.
4. **Provider Review:** Providers review suggested batches and accept or reject collection opportunities.
5. **Collection Tracking:** Providers record collected volumes and monitor collection progress.
6. **Disposal Documentation:** Providers upload disposal evidence for administrative review.
7. **Administrative Review:** Administrators review submitted evidence and update its verification status.
8. **Reporting:** The reporting dashboard summarizes operational activity and recorded volumes.

## ✨ Key Features

### 🌱 Farm Dashboard
- Feedwater and recovery-rate inputs.
- Automatic brine volume estimation.
- Collection request submission.
- Request status tracking.

### 🚚 Provider Dashboard
- Intelligent collection batch suggestions.
- Explainable matching criteria.
- Provider acceptance and rejection workflow.
- Collection volume recording.
- Disposal evidence uploads.

### 🛡️ Admin Dashboard
- Overview of platform activity.
- Collection request monitoring.
- Disposal evidence review.
- Evidence approval and rejection tracking.

### 📊 Reports & Analytics
- Reported brine volumes.
- Collected volume summaries.
- Evidence-verified disposal volumes.
- Request and collection status breakdowns.
- Location-based operational summaries.
- CSV data export.

## 🧠 Intelligent Matching Engine

HYDROVORA uses a deterministic, rule-based matching engine to generate collection suggestions.

The engine evaluates:

| Criteria | Purpose |
|---|---|
| Location | Checks provider service-area coverage |
| Stream Profile | Checks configured accepted profiles |
| Availability | Checks overlapping collection windows |
| Capacity | Ensures the combined suggested volume fits provider capacity |

The system generates transparent and explainable recommendations for provider review.

A compatibility match is not a chemical compatibility assessment or authorization to physically mix, transport, treat, or dispose of brine. These activities require appropriate technical verification, handling procedures, capacity checks, and regulatory approval.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend application |
| Vite | Development and build tooling |
| Tailwind CSS | User interface styling |
| Supabase | Database and storage |
| React Router | Application navigation |
| Recharts | Data visualization |
| Lucide React | Interface icons |
| Vitest | Testing |
| Vercel | Deployment |

## 🖥️ Live Demo

Explore the deployed application:

**[Open HYDROVORA Live Demo](https://hydrova-three.vercel.app)**

The application includes dedicated interfaces for farm operations, collection providers, administration, and reporting.

## ⚡ Run Locally

### Prerequisites

- Node.js
- npm
- A Supabase project configured with the required database schema and policies.

### 1. Clone the repository

```bash
git clone https://github.com/WinterMidnight/hydrova-src.git
cd hydrova-src
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root.

Use the variable names expected by `src/services/supabase.js`.

Example:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_public_key
```

Use only the appropriate public client key in frontend configuration. Never expose Supabase service-role or secret keys.

### 4. Start the development server

```bash
npm run dev
```

### 5. Build for production

```bash
npm run build
```

## 🔐 Security, Data & Limitations

HYDROVORA is currently a prototype demonstration.

- Demonstration records use synthetic data.
- Displayed indicators are not independently verified environmental outcomes.
- The application does not perform laboratory chemistry analysis.
- Matching suggestions do not authorize physical brine mixing or disposal.
- The platform does not replace environmental permits, professional assessments, or regulatory approvals.
- Database access and storage policies require appropriate security review before production use.
- Administrative evidence review within the prototype is not independent regulatory verification.

## 🚀 Future Development

Potential future enhancements include:

- Integration with real brine composition and laboratory data.
- Chemistry-aware compatibility assessment.
- GIS-based collection route optimization.
- Verified treatment and disposal partner integrations.
- Resource recovery and circular-economy opportunities.
- Environmental monitoring integrations.
- Secure role-based access and audit trails.
- Real-world pilot testing and independently validated impact measurement.

## 🌍 Vision

HYDROVORA explores how digital coordination, transparent records, and intelligent operational matching could contribute to more responsible brine management.

Its long-term vision is to connect brine sources, collection providers, and oversight processes through a unified information network.

**Smarter Water. Smarter Solutions.**

---

## 👩‍💻 Author

**Concept, Design & Development:** Mariyam S.

Developed independently as a hackathon project.

---

*HYDROVORA is a prototype demonstration. It does not claim real-world environmental impact, operational partnerships, regulatory certification, or independently verified environmental outcomes.*
