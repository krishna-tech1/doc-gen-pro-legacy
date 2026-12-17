# Doc Gen Pro (Legacy Prototype)

> [!NOTE]
> **Archived / Legacy Repository:** This project has been superseded by [campusdoc-automation-system](https://github.com/krishna-tech1/campusdoc-automation-system).

Early prototype for template-driven college `.docx` and PDF document generation built with **FastAPI**, **docxtpl**, **OpenAI SDK**, and a **React + Vite + Tailwind** frontend.

**Live Deployment:** [https://doc-gen-pro.vercel.app](https://doc-gen-pro.vercel.app)

## Tech Stack

- React & Vite + Tailwind CSS v4
- FastAPI & SQLAlchemy + PostgreSQL
- python-docx & docxtpl
- OpenAI SDK

## Project Structure

- `backend/` — FastAPI routes, template engine, models, and generated outputs
- `frontend/` — Vite + React UI and design system docs
- `IMPLEMENTATION_CHECKLIST.md` — Template integration checklist

## Getting Started

```bash
git clone https://github.com/krishna-tech1/doc-gen-pro-legacy.git
cd doc-gen-pro-legacy/backend && pip install -r requirements.txt && python run_server.py
cd ../frontend && npm install && npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
