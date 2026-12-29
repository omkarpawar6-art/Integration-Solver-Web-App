# Integra — Integration Solver Web App

A full-stack web application for solving **definite** and **indefinite** mathematical integrals using symbolic computation. Built with React, TypeScript, Express, Nerdamer, KaTeX, and PostgreSQL (Drizzle ORM) — plus a zero-setup **standalone browser demo** (`docs/index.html`) that runs directly in your browser.

![Integra — Symbolic Integration Solver Preview](docs/preview.png)

> *Try it directly in your browser using [`docs/index.html`](docs/index.html) (no server or database required), or run the full-stack app locally on `http://localhost:5000`.*

## Browser Demo (No Server Required)

You can run Integra immediately in any modern browser using the standalone client-side demo in [`docs/index.html`](docs/index.html):

1. **Direct open:** Download or clone this repo and open `docs/index.html` in your browser.
2. **Local HTTP server (optional):**
   ```bash
   python3 -m http.server 8080 --directory docs
   ```
   Then open `http://localhost:8080` in your browser.

*(The browser demo computes integrals locally with Nerdamer, renders formulas with KaTeX, and saves history in `localStorage`. When enabled under **Settings → Pages** pointing to `main` → `/docs`, GitHub Pages serves it at `https://omkarpawar6-art.github.io/Integration-Solver-Web-App/`.)*

## Features

- **Symbolic Integration Engine** — Computes antiderivatives (indefinite) and definite integrals using [Nerdamer](https://nerdamer.com/) (`Calculus`, `Algebra`, `Solve`, and `Extra` modules).
- **Symbolic Bounds Support** — Supports symbolic integration limits such as `pi` for definite integrals.
- **Crisp Math Typesetting** — Renders results and history entries in LaTeX using [KaTeX](https://katex.org/).
- **Quick Presets** — One-click starter expressions (`x^2`, `sin(x)`, `1/x`, `e^x`).
- **Calculation History** — Stores the 50 most recent calculations in PostgreSQL with Drizzle ORM (or `localStorage` in the standalone browser demo), with a confirmation dialog to clear history.
- **End-to-End Validation** — Shared Zod schemas and route definitions across frontend and backend (`shared/schema.ts` and `shared/routes.ts`).
- **Modern Responsive UI** — Built with React, Tailwind CSS, Radix UI primitives, and Framer Motion animations.

## Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Radix UI, Wouter, React Hook Form, TanStack Query, Framer Motion, KaTeX
- **Backend:** Node.js, Express, TypeScript, Zod, Nerdamer
- **Database:** PostgreSQL with Drizzle ORM (`drizzle-kit` for schema push)

## Project Structure

```text
Integration-Solver-Web-App/
├── client/
│   ├── public/          # Static assets (favicon)
│   └── src/
│       ├── components/  # Layout, MathRenderer, Radix UI primitives
│       ├── hooks/       # React Query hooks (use-integration, toast, mobile)
│       └── pages/       # Calculator and History pages
├── server/
│   ├── db.ts            # PostgreSQL pool and Drizzle setup
│   ├── index.ts         # Express server entry (serves API + client on port 5000)
│   ├── routes.ts        # /api/integrate and /api/history handlers
│   ├── storage.ts       # DatabaseStorage implementation
│   └── vite.ts          # Vite dev middleware setup
├── shared/
│   ├── routes.ts        # Shared API route definitions and Zod contracts
│   └── schema.ts        # Drizzle PostgreSQL schema (calculations table)
├── docs/
│   ├── index.html       # Standalone client-side browser demo
│   └── preview.png      # Preview banner image
└── script/
    └── build.ts         # Production build script
```

## Full-Stack Local Setup

### Prerequisites

- Node.js (v18+)
- PostgreSQL database
- npm

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/omkarpawar6-art/Integration-Solver-Web-App.git
   cd Integration-Solver-Web-App
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Set `DATABASE_URL` to your PostgreSQL connection string:
   ```bash
   export DATABASE_URL="postgresql://user:password@localhost:5432/integral_solver"
   ```

4. **Push the database schema**
   ```bash
   npm run db:push
   ```

5. **Start the development server**
   ```bash
   npm run dev
   ```
   Both the frontend and API are served on `http://localhost:5000` (configurable via `PORT`).

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Express + Vite development server on port `5000` |
| `npm run build` | Build the client and bundle the server (`dist/`) |
| `npm start` | Run the production server (`dist/index.cjs`) |
| `npm run check` | Run TypeScript type checking (`tsc`) |
| `npm run db:push` | Push the Drizzle schema to PostgreSQL |

## API Endpoints

All routes are defined in [`shared/routes.ts`](shared/routes.ts) and implemented in [`server/routes.ts`](server/routes.ts).

### `POST /api/integrate`
Evaluate a definite or indefinite integral and save the calculation to history.

Request body:
```json
{
  "expression": "x^2 + sin(x)",
  "variable": "x",
  "type": "indefinite"
}
```
For definite integrals, set `"type": "definite"` and include `"lowerBound"` and `"upperBound"` (strings, e.g., `"0"` and `"pi"`).

Response (`200 OK`):
```json
{
  "result": "1/3*x^3-cos(x)",
  "latex": "\\frac{1}{3}x^{3}-\\cos(x)",
  "id": 1
}
```

### `GET /api/history`
Return up to the 50 most recent saved calculations ordered by `createdAt` descending.

### `DELETE /api/history`
Clear all saved calculations (`204 No Content`).

## Roadmap

- [ ] Step-by-step derivation breakdown
- [ ] Interactive plot / shaded area visualization for definite integrals
- [ ] Export solutions as LaTeX or PDF
- [ ] User accounts and per-user saved history

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to your branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## Author

**Omkar Pawar** — [GitHub](https://github.com/omkarpawar6-art)
