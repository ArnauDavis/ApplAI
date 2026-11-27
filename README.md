# ApplyWise

A local-first AI job search assistant and application tracker that parses job postings, evaluates role fit against your custom career profile using **Ollama**, generates tailored cover letters, and persists everything in **PostgreSQL (Neon)**.

**Link to project:** Designed to run locally on your machine (no live public link required — keeps your career data private and runs local LLM inference via Ollama).

<div style="height: 200px; overflow: hidden;">
    <img src="frontend\public\ollamaCoverLetterDemo.gif" style="height: auto; width: 100%; object-fit: cover; transform: translateY(-30px);" alt="project-demo-gif"/>
</div>

## Technologies Used

<p>
  <a href="https://www.typescriptlang.org/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" alt="TypeScript" width="64" /></a>&nbsp;
  <a href="https://react.dev/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" alt="React" width="64" /></a>&nbsp;
  <a href="https://vite.dev/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vitejs/vitejs-original.svg" alt="Vite" width="64" /></a>&nbsp;
  <a href="https://tailwindcss.com/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" width="64" /></a>&nbsp;
  <a href="https://nodejs.org/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" alt="Node.js" width="64" /></a>&nbsp;
  <a href="https://www.prisma.io/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/prisma/prisma-original.svg" alt="Prisma" width="64" /></a>&nbsp;
  <a href="https://neon.tech/"><img src="https://neon.tech/favicon/favicon.svg" alt="Neon" width="64" /></a>&nbsp;
  <a href="https://www.postgresql.org/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="64" /></a>&nbsp;
  <a href="https://ollama.com/"><img src="https://cdn.simpleicons.org/ollama/111827" alt="Ollama" width="64" /></a>
</p>

| Area | Technologies and documentation |
| --- | --- |
| Frontend | [TypeScript](https://www.typescriptlang.org/docs/), [React](https://react.dev/), [Vite](https://vite.dev/), [Tailwind CSS](https://tailwindcss.com/docs) |
| Backend and data | [Node.js](https://nodejs.org/docs/), [Prisma](https://www.prisma.io/docs), [Neon](https://neon.tech/docs) (Serverless [PostgreSQL](https://www.postgresql.org/docs/)) |
| Local AI inference | [Ollama](https://docs.ollama.com/) |

<br>

## The Problem & Why I Built This:

Job hunting usually means repeating the same exhausting loop across dozens of tabs: reading long job descriptions, trying to figure out if your skills and experience actually match what they want, rewriting cover letters from scratch, and losing track of which roles you already applied to. On top of that, pasting your personal work history into cloud AI tools every day adds friction and recurring API costs.

I built this application to solve all of those bottlenecks in one place:

- **Zero API Costs & Full Privacy:** By running inference locally through **Ollama**, the app analyzes job descriptions and drafts cover letters directly on your machine without sending your resume data to third-party AI APIs.
- **Run Once, Save Forever:** Generating fit reports and cover letters takes compute time. By persisting every `Job`, `analysis` report, and `coverLetter` in a **Neon PostgreSQL** database, each job only ever needs to be analyzed or drafted once.
- **Tailored to Your Real Background:** Instead of generic prompts, Ollama evaluates roles against your structured profile—including your summary, skills, work experience, education, and technical projects.

<br>

## How It Works:

- **Editable Career Profile:** Create and update your core profile (`name`, `summary`, `skills`) alongside detailed entries for `Experience`, `Education`, and `Project` items whenever your background evolves.
- **Job Link Ingestion & Parsing:** Paste a link to a job posting and the app extracts a default job description from the page, saving the role under your profile.
- **AI Fit Analysis Report:** Run an Ollama analysis comparing the parsed job description and requirements against your customized profile to generate a structured fit report.
- **Tailored Cover Letter Generation:** Whether a role is a 10/10 match or a stretch, trigger Ollama to generate a custom cover letter grounded in your actual experience and projects.
- **Application Pipeline Tracking:** Track every job across stages (`Applied`, `Interviewed`, `Rejected`, `Offer Given`, `Job Accepted`, etc.) with custom notes.

<br>

## How It's Made:

> Data Architecture & Data Flow

I used **PostgreSQL** hosted on **Neon** with **Prisma ORM** (`prisma-client-js`) alongside **TypeScript**, **React**, and **Tailwind CSS** to model a candidate's career profile, saved job postings, cached AI outputs, and application statuses.

`UserProfile` is the root entity for each user. Deleting a `UserProfile` cascades (`onDelete: Cascade`) to all owned records, and deleting a `Job` cascades to its linked `Application` records.

| Model | Purpose | Key Relations & Notes |
| :--- | :--- | :--- |
| **`UserProfile`** | Core candidate identity, summary, and skill set | One-to-many with `Experience`, `Education`, `Project`, `Job`, and `Application` |
| **`Experience`** | Work history entries | Belongs to `UserProfile` (`userProfileId`); optional `endDate` for current roles |
| **`Education`** | Academic background (`school`, `degree`, `field`) | Belongs to `UserProfile` (`userProfileId`) |
| **`Project`** | Portfolio/side projects and tech stack (`technologies`) | Belongs to `UserProfile` (`userProfileId`) |
| **`Job`** | Saved or targeted job postings | Belongs to `UserProfile`; stores optional `url`, `coverLetter`, and `analysis` (`Json?`); one-to-many with `Application` |
| **`Application`** | Application pipeline state (`status`, `notes`) | Belongs to both `Job` (`jobId`) and `UserProfile` (`userProfileId`) |

### 1. Profile & Background Ingestion
1. A user creates or updates their **`UserProfile`** (`name`, `summary`, `skills`).
2. Supporting career data is attached via `userProfileId` across **`Experience`**, **`Education`**, and **`Project`**.
3. Together, these records form the structured source of truth for a candidate's background.

### 2. Job Capture, Analysis & Drafting
1. A user saves a target role into **`Job`** (`title`, `company`, `description`, optional `url`) linked to their **`UserProfile`**.
2. Application workflows read the `UserProfile` (and related background records) alongside the `Job` record via local **Ollama** inference to populate:
   - `analysis` (`Json?`) — structured evaluation/matching data.
   - `coverLetter` (`String?`) — generated or edited cover letter text.

### 3. Application Tracking
1. When the user applies or tracks progress on a role, an **`Application`** record is created linking `jobId` and `userProfileId`.
2. `status` and `notes` track progression over time while preserving foreign-key integrity to both the `Job` and `UserProfile`.
3. Cascading deletes (`onDelete: Cascade`) ensure removing a `UserProfile` cleans up all child records, and removing a `Job` removes its associated `Application` entries.

<br>

> Local LLM Integration (Ollama)

Instead of relying on external paid LLM endpoints, the application communicates with a local **Ollama** server. Keeping the profile broken into explicit relational models (`skills`, `Experience`, `Education`, `Project`) rather than one giant text blob makes it straightforward to assemble structured context so Ollama can compare concrete job requirements against specific past roles and tech stacks.

<br>

## Getting Started (Local Setup):

To run this project locally and save your profiles, job analyses, cover letters, and application statuses, you need to clone the repository, set up your backend environment file with a PostgreSQL database URL (such as a **Neon** connection string), and run Ollama locally.

### Prerequisites
- **Node.js** (v18+ recommended)
- **Ollama** installed and running locally (`ollama serve`) with a pulled model (e.g., `ollama pull llama3`)
- A **PostgreSQL** database connection string (such as a **Neon** database)

### Installation

1. **Clone the repository and enter the project directory**

```bash
git clone [https://github.com/](https://github.com/)[your-username]/[your-repo-name].git
cd [your-repo-name]
```

2. **Install dependencies**

```bash
npm install
```

3. **Configure `backend/.env` for database persistence**
   Create a `.env` file inside the `backend/` folder (`backend/.env`) so your data is saved to PostgreSQL:

```env
DATABASE_URL="postgresql://neondb_owner:[password]@[host].aws.neon.tech/neondb?sslmode=require"
```

4. **Generate the Prisma client and push the schema**

```bash
npx prisma generate
npx prisma db push
```

5. **Start the application**

```bash
npm run dev
```

<br>

## Optimizations:

There are several areas I plan to expand as the tool grows:

- **Resume PDF Export:** Export generated cover letters or tailored resume summaries directly to formatted PDF files ready for submission.
- **Model Switching in the UI:** Allow switching between different local Ollama models (e.g., fast lightweight models for quick job screening vs. larger models for cover letter writing).
- **Fallback Scraper / Manual Paste Enhancements:** Add smarter HTML parsing for JavaScript-heavy job boards that block standard server-side fetches.
- **Application Analytics:** Add summary metrics showing response rates, interview conversion rates, and top missing skills across analyzed jobs.

<br>

## Lessons Learned:

> Designing Relational Schemas for AI Context

Structuring a user's background into separate Prisma models (`Experience`, `Education`, `Project`) rather than a single text field made both profile editing and prompt construction much cleaner. Updating one job title or adding a new project automatically updates the context used for all future Ollama analyses.

<br>

> Caching Expensive LLM Outputs in PostgreSQL

Local inference with Ollama is free and private, but it isn't instantaneous. Storing `analysis` as a `Json?` column and `coverLetter` as a `String?` column directly on the `Job` model taught me how effective database-level caching is for AI workflows—turning multi-second generation steps into instant database reads after the first run.

<br>

> Modeling Many-to-One Tracking with Cascade Rules

Separating `Job` (the parsed listing and AI artifacts) from `Application` (the user's `status` and `notes`) kept the data model clean while using Prisma's `onDelete: Cascade` ensured that deleting a job or profile never leaves orphaned records behind.