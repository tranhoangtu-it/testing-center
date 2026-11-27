# react-typescript-sandbox (Testing Center)

[![React](https://img.shields.io/badge/React_18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

React 18 + TypeScript + Vite interactive certification Testing Center application (including HL7 FHIR practice exam data) styled with Tailwind CSS and Headless UI.

## Features

- **Structured Exam Lifecycle** — Configurable setup (`ExamSetup.tsx`), live timed runner (`ExamRunner.tsx` + `Timer.tsx`), navigator (`QuestionList.tsx`), pass/fail grading (`ResultScreen.tsx`, `FailScreen.tsx`), and post-exam review (`ExamReview.tsx`).
- **JSON Exam Datasets** — Ships ready-to-load practice banks in `public/exams/exams.json` and `public/exams/hl7-fhir.json`.
- **Accessible UI Primitives** — Built with `@headlessui/react`, `lucide-react`, `class-variance-authority`, and `@tailwindcss/forms`.
- **Strict Type Safety & Linting** — Configured with `tsc --noEmit` + Vite production bundling and strict ESLint (`--max-warnings 0`).

## Architecture

```mermaid
flowchart TD
  App[src/App.tsx] --> TC[components/TestingCenter]
  TC --> Setup[ExamSetup.tsx]
  Setup -->|Fetch exam JSON| Exams[(public/exams/*.json)]
  Setup --> Runner[ExamRunner.tsx]
  Runner --> QDisplay[QuestionDisplay.tsx]
  Runner --> QList[QuestionList.tsx]
  Runner --> Timer[Timer.tsx]
  Runner -->|Pass / Fail| Result[ResultScreen.tsx / FailScreen.tsx]
  Result --> Review[ExamReview.tsx]
```

## Quick Start

```bash
npm install
npm run dev
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Vite development server |
| `npm run build` | Type-check (`tsc --noEmit`) and build production bundle |
| `npm run lint` | Run ESLint with `--max-warnings 0` |
| `npm run preview` | Preview production bundle locally |

## License

See [LICENSE](./LICENSE) for details.
