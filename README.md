# Mirror — AI-Powered Resume Intelligence Platform

Mirror is an AI-powered resume analysis and optimization platform designed to evaluate resumes from the perspective of Applicant Tracking Systems (ATS), recruiters, and technical hiring managers.

It helps candidates identify weaknesses, understand job-description alignment, improve resume content, and make informed decisions through evidence-based analysis and controlled resume comparisons.

Rather than focusing solely on resume scores, Mirror emphasizes actionable feedback, technical credibility, and fact-preserving improvements.

## Features

- **ATS Compatibility Analysis:** Evaluates resume structure, formatting, and screening compatibility.
- **Job Description Matching:** Analyzes alignment between a candidate's resume and a target job description.
- **Recruiter-Level Evaluation:** Identifies weak descriptions, missing information, and areas that may affect recruiter perception.
- **Technical Resume Analysis:** Evaluates technical skills, projects, and the credibility of experience claims.
- **Evidence-Based Feedback:** Provides supporting signals and explanations for evaluation results.
- **Actionable Recommendations:** Suggests specific improvements instead of generic resume advice.
- **AI Language Audit:** Identifies generic, vague, or AI-sounding resume content.
- **Resume Revision:** Generates an improved resume version while aiming to preserve the candidate's original facts.
- **Mirror Test:** Enables controlled comparisons between different resume versions.
- **A/B Resume Comparison:** Compares original and revised resumes to identify changes in evaluation results.

## Tech Stack

### Frontend
- JavaScript
- React.js
- Vite
- Tailwind CSS

### Backend
- Node.js
- Native HTTP Server
- JavaScript ES Modules

### AI Integration
- Google Gemini API
- `@google/genai`
- Structured JSON Responses

### Deployment
- Vercel — Frontend
- Render — Backend

## Architecture

Mirror follows a frontend-backend architecture.

```text
                ┌──────────────────────┐
                │       Frontend       │
                │     React + Vite     │
                │     Tailwind CSS     │
                └──────────┬───────────┘
                           │
                           │ HTTP Requests
                           ▼
                ┌──────────────────────┐
                │       Backend        │
                │      Node.js         │
                │     API Server       │
                └──────────┬───────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ Evaluate │ │  Revise  │ │ Compare  │
        │  Resume  │ │  Resume  │ │ Versions │
        └──────────┘ └──────────┘ └──────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │    Gemini API        │
                │  AI-Powered Analysis │
                └──────────────────────┘
```

## How It Works

1. The user provides a resume and optionally a target job description.
2. Mirror evaluates the resume across relevant hiring criteria.
3. The platform generates analysis, evidence, and improvement recommendations.
4. A revised resume version can be generated based on the identified weaknesses.
5. The user can compare the original and revised versions through the Mirror Test.
6. Evaluation differences help the user understand the impact of specific changes.

## Project Structure

```text
Mirror/
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   │   └── evaluate.js
│   │   ├── services/
│   │   │   └── evaluateApplication.js
│   │   ├── components/
│   │   └── ...
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── server.js
│   ├── routes/
│   ├── services/
│   └── package.json
│
└── README.md
```

*Note: Update the folder structure to match the actual repository.*

## Getting Started

### Prerequisites

- Node.js
- npm
- Google Gemini API Key

### Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd Mirror
```

Install frontend dependencies:

```bash
cd frontend
npm install
```

Install backend dependencies:

```bash
cd ../backend
npm install
```

### Environment Variables

Create a `.env` file in the backend directory.

```env
GEMINI_API_KEY=your_api_key_here
PORT=5000
```

Never expose API keys in frontend code or commit environment files to GitHub.

### Running the Application

Start the backend:

```bash
cd backend
npm start
```

Start the frontend in a separate terminal:

```bash
cd frontend
npm run dev
```

Open the local development URL provided by Vite.

## Design Philosophy

Mirror is built around three principles:

- **Clarity:** Resume feedback should be understandable and actionable.
- **Credibility:** Improvements should not introduce fabricated skills, experiences, or achievements.
- **Comparison:** Candidates should be able to understand how changes affect their resume evaluation.

## Limitations

- AI-generated evaluations are indicative and do not guarantee ATS selection or interview shortlisting.
- Resume scores may vary depending on the evaluation model and job description.
- Recommendations should be reviewed by the candidate before applying.
- AI analysis cannot fully replicate the decision-making process of individual recruiters.

## Future Improvements

- Improved resume parsing for multiple file formats.
- More robust resume evaluation and scoring mechanisms.
- Enhanced fact-preservation validation.
- Resume history and version management.
- Comprehensive automated testing.
- User authentication and secure resume storage.

## Author

**Gungun Kumari**

B.Tech Computer Science and Engineering  
AI & Data Science

GitHub: [gunguncodes](https://github.com/gunguncodes)

---

Mirror — Understand your resume. Improve your signal.