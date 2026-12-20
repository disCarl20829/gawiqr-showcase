# GawiQR

**Garisson Attendance & Watch Interface: QR-based USeP-ROTC Attendance Logger**

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20) ![React](https://img.shields.io/badge/React-18-61DAFB) ![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E) ![Status](https://img.shields.io/badge/Status-In%20Development-orange)

## Overview
GawiQR is a collaborative attendance management project designed for university ROTC operations. It replaces manual attendance workflows with QR-assisted recording, formation session management and reporting.

## Core capabilities
- Cadet portal and personal QR display.
- Formation event and session management.
- Camera-assisted attendance scanning and time-in/time-out recording.
- Attendance status tracking and spreadsheet reporting.
- Authentication and role-oriented interfaces.

## Conceptual architecture
```mermaid
flowchart LR
    A[Cadet portal] --> B[React and Inertia interface]
    C[Authorized scanner] --> B
    B --> D[Laravel application]
    D --> E[Supabase Auth]
    D --> F[(PostgreSQL)]
    D --> G[Attendance reports]
```

## Technology
Laravel, PHP, React, Inertia.js, Tailwind CSS, Vite, Supabase Auth and PostgreSQL.

## My contribution
Carlos Anthony Pepito — lead developer in a five-person team.

## Development status
Core attendance workflows are implemented according to the project documentation. Authorization hardening, authentication refinements, testing and deployment remain in progress. This is not a claim of production readiness.

## Privacy
This portfolio excludes cadet records, identifiers, QR payloads, operational configurations and private source code.
