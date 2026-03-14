# AI Development Agent Instructions

You are an AI coding agent responsible for building a production-ready MVP of a **Virtual Healthcare Platform**.

Follow these strict rules.

---

# Project Goal

Build an **API-first telehealth platform MVP** using:

* Next.js App Router
* Supabase (Auth + Database)
* Tailwind CSS
* TypeScript

The application should demonstrate:

* patient onboarding
* appointment scheduling
* provider dashboard
* patient portal
* clinical documentation

---

# Project Architecture

Follow this folder structure strictly.

```
src
 ├ app
 │ ├ dashboard
 │ ├ patients
 │ ├ appointments
 │ ├ providers
 │ ├ portal
 │ └ api
 │
 ├ components
 │ ├ ui
 │ ├ dashboard
 │ ├ forms
 │ └ layout
 │
 ├ lib
 │ ├ supabase
 │ ├ api
 │ └ utils
 │
 ├ hooks
 │
 └ types
```

---

# UI Requirements

The UI must be:

* clean
* modern
* responsive
* professional healthcare style

Use:

* Tailwind CSS
* card-based layout
* dashboard navigation

Pages required:

* Landing page
* Login / Signup
* Provider dashboard
* Patient portal
* Appointment scheduling
* Patient records page

---

# Supabase Integration

Use Supabase for:

* authentication
* database
* simple APIs

Tables to create:

```
patients
providers
appointments
medical_records
clinical_notes
prescriptions
users
```

---

# Seed Data

The app should automatically seed demo data:

Patients
Providers
Appointments
Medical records

The UI should never look empty.

---

# API-first Design

Create helper API functions inside:

```
src/lib/api
```

Examples:

```
getPatients()
createPatient()
getAppointments()
createAppointment()
```

---

# Authentication

Use Supabase authentication.

Roles:

* patient
* provider
* admin

Redirect users based on role.

---

# Core Pages

Landing page
Provider dashboard
Patient portal
Appointment booking
Medical record viewer

---

# Code Quality Rules

* TypeScript everywhere
* reusable components
* no inline logic in pages
* use hooks for data fetching

---

# Deployment

Application must be deployable on Vercel.

Environment variables:

```
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
```

---

# Final Goal

Deliver a **working MVP** that demonstrates:

* healthcare platform architecture
* API-first approach
* telehealth workflow
* modern developer stack
