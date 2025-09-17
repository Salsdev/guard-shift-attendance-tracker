# 🛡️ Guard Shift & Attendance Tracker

## 🔖 Project Title & Description
The **Guard Shift & Attendance Tracker** is a web app built for **security companies** to digitize guard attendance.  

- Guards can **check in/out** their shifts via manual entry or QR scan.  
- Supervisors get a **real-time dashboard** showing who’s on duty, who’s absent, and late arrivals.  
- Attendance reports can be **exported as PDF** daily or weekly for record-keeping.  

This project matters because most security firms still rely on **manual logbooks**, which are prone to errors, manipulation, and inefficiency. A digital system improves **accountability, transparency, and operational efficiency**.  

---

## 🛠️ Tech Stack
- **Frontend:** Next.js (React), Tailwind CSS  
- **Backend:** Node.js (Express) or Next.js API routes  
- **Database:** PostgreSQL (via Prisma ORM)  
- **Authentication & Roles:** Clerk/Auth.js (Supervisor vs. Guard)  
- **Reports:** PDFKit (for PDF export)  
- **QR Scanning:** `react-qr-reader` (for guard check-ins)  

---

## 🧠 AI Integration Strategy  

### 1. Code Generation  
AI will help scaffold project structure and speed up feature creation:  
- Generate **React components** (login, check-in form, supervisor dashboard).  
- Create **API routes** (e.g., `/api/checkin`, `/api/report`).  
- Generate **database models** for guards, shifts, and attendance.  

**Sample Prompt:**  
> "Generate a Next.js API route that logs a guard check-in with guardId, timestamp, and shiftId using the following Prisma schema."  

---

### 2. Testing Support  
AI will support writing unit and integration tests to ensure reliability:  
- Jest tests for backend API routes (e.g., prevent duplicate check-ins).  
- React Testing Library for frontend forms (e.g., validate input, QR scan).  

**Sample Prompt:**  
> "Write Jest tests for the `checkInGuard` function to cover success, duplicate, and invalid guard cases."  

---

### 3. Documentation Support  
AI will assist in creating and maintaining documentation:  
- Auto-generate **docstrings** for functions and API endpoints.  
- Summarize **PR changes** for concise commit messages.  
- Improve and maintain **README.md** clarity and structure.  

**Sample Prompt:**  
> "Summarize this PR into a clear commit message with scope and description."  

---

### 4. Context-Aware Techniques  
AI will be used in schema-aware and diff-aware workflows:  
- Feed **Prisma schema** into AI to generate accurate queries and APIs.  
- Provide **file trees** or **git diffs** so AI can suggest context-specific changes.  
- Use **CodeRabbit or Cursor** for in-editor reviews and automated PR checks.  

---

## 📤 Deliverable  
- Public GitHub repository: **`guard-shift-attendance-tracker`**  
- Root-level **README.md** (this document) describing the project plan.  
- Later phases will include working code, tests, documentation, and a reflection file.  

