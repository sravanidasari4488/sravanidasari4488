# Sravani Dasari

Final-year Computer Science student at Vellore Institute of Technology (Andhra Pradesh), graduating May 2027. I build and ship full-stack and applied-ML systems: medical imaging pipelines, real-time tracking, developer tooling, search and geospatial analytics.

Open to software engineering, AI/ML and data roles. Long-term interest in space-tech and research.

[Portfolio](https://portfolio-alpha-lilac-9jfd9q54ul.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/sravani-dasari-8b6ab42ba/) · [Email](mailto:sravanidasari4488@gmail.com)

## Featured: 3D Brain Tumour Reconstruction and Risk Analysis

[Baselines (2D U-Net, GGMM)](https://github.com/sravanidasari4488/3D_MRI) · Team capstone

A pipeline that turns brain MRI (BraTS and de-identified clinical scans) into tumour segmentations and interactive 3D reconstructions. The final model is a 3D SegResNet, chosen over GGMM and 2D U-Net baselines. Segmented tumour volumes are checked against the clinical ellipsoid (ABC/2) estimate. My part: literature survey, preprocessing, model training, post-processing, manual ITK-SNAP correction of predictions on real cases, and deployment. Python, MONAI, PyTorch, SimpleITK.

## Selected work

| Project | What it does | Stack |
|---|---|---|
| [Webhook Debugger](https://github.com/sravanidasari4488/webhook-debugger) | Capture, inspect, replay and mock webhooks in real time. Redis read cache with dual TTLs; per-session STOMP streaming. | Java 17, Spring Boot, PostgreSQL, Redis, WebSockets, Docker |
| [Campus Bus Tracker](https://github.com/sravanidasari4488/TransportVIT) | Live bus tracking across 20 university routes. Room-based Socket.IO, Haversine arrival detection, custom GPS hardware. University-funded. | React Native, Express, MongoDB, Socket.IO, Arduino |
| [Last Mile Delivery](https://github.com/sravanidasari4488/LastMileDelivery) | Order, pricing and delivery platform with a zone-based rate engine, Haversine auto-assignment of agents and an audited status history. Hosted on Render. | React, Express, PostgreSQL (raw SQL), JWT |
| [BondLens](https://github.com/sravanidasari4488/BondLens) | Valuation engine for illiquid Indian corporate bonds: point yield and price with calibrated uncertainty intervals, evaluated as-of with no look-ahead. Reproducible Docker run and Streamlit desk. | Python, Streamlit, Docker, pytest |
| [OrbitWatch](https://github.com/sravanidasari4488/OrbitWatch) | Predicts satellite passes over your location and scores visibility from 0 to 100 using orbit geometry, cloud cover and illumination. Custom SGP4 implementation validated against the reference library. | Kotlin, Ktor, Jetpack Compose, Room |
| [IncidentDesk](https://github.com/sravanidasari4488/incident-desk) | Incident tracker with an enforced status workflow, optimistic concurrency (409 on stale updates) and 36 automated tests. | MERN, Vitest, Supertest |

More: [NagarDrishti](https://github.com/sravanidasari4488/sia) (Sentinel-2 geospatial risk analysis) · [Semantic Search System](https://github.com/sravanidasari4488/semantic-search-system) (FAISS, FastAPI) · [Community Issue Tracker](https://github.com/sravanidasari4488/community-issue-tracker) (Next.js, Prisma, Mapbox) · Context-Aware Doc Q&A: [Python version](https://github.com/sravanidasari4488/ContextAwareDoc) and [React version](https://github.com/sravanidasari4488/context-aware-doc)

## Experience

**Full-Stack Developer Intern, Only Click** (Sep 2025 – Mar 2026). Worked with the founding team on production apps serving 500+ active users: authentication fixes, database work and the admin dashboard. Next.js, Express, PostgreSQL, JWT.

## Stack

**Languages:** Java, Python, TypeScript, JavaScript, Kotlin, SQL
**Web and mobile:** React, Next.js, React Native, Spring Boot, Node.js, FastAPI
**Data and ML:** PostgreSQL, MongoDB, Redis, PyTorch, MONAI, FAISS, Google Earth Engine
**Cloud:** AWS Certified Cloud Practitioner · Docker · Render · Railway · Vercel
