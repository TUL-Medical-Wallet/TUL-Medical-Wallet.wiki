# HealthPass Prototype

As part of the **Develop** phase, the pod built **HealthPass** — an application prototype that lets patients enter their medical information once and share it with any provider at check-in, eliminating the need to refill the same intake forms at every new visit.

The source code is available at: [hie-prototype](https://github.com/ZeinaShreif/hie-prototype)

## How It Works

**Health record entry**: Patients fill in their record once, covering personal details, emergency contacts, allergies, medications, vaccinations, procedures, and insurance.

**Flexible sharing at check-in**: At any check-in, patients can share their record with a provider via QR code, shareable link, clipboard copy, or printout.

**Patient-controlled access**: Patients decide exactly which sections of their record are shared and can revoke access at any time.

**Audit log**: Every share event is tracked, including the method used, a timestamp, and a label, giving patients full visibility into how their data has been shared.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19 + Vite + TypeScript |
| Styling | Tailwind CSS 4 |
| State management | Zustand |
| Prototype persistence | localStorage *(swappable for a real backend in production)* |
| Testing | Vitest + Testing Library |