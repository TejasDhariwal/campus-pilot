# CampusPilot

CampusPilot is a Django-based student notice workspace that turns college announcements into organized deadlines, actions, sections, and personalized plans. Students can upload PDF or image notices, review extracted information, complete tasks privately, filter notices by profile eligibility, and build a campus schedule around important dates.

## 1. What is this?

CampusPilot is a full-stack web application for organizing academic and administrative announcements.

### Key features

- **AI-powered notice extraction:** Extracts document titles, summaries, deadlines, instructions, sections, and eligibility criteria from PDF, JPEG, PNG, and WEBP uploads.
- **Student accounts and profiles:** Supports email-based signup and login with academic, demographic, and eligibility-related profile fields.(coming soon)
- **Personalized notice filtering:** Uses structured eligibility criteria to show, hide, or leave notices unclassified when profile information is missing or criteria are ambiguous.(coming soon)
- **Deadline intelligence:** Normalizes clear calendar dates and categorizes deadlines as overdue, due today, urgent, soon, or upcoming.
- **Private student actions:** Completion status, dismissed dates, hidden notices, and custom plan items are stored per account without changing the shared notice.
- **Proposed plans:** Connects extracted actions to clear deadlines and allows students to edit or replace suggested plan items.
- **Read-only APIs:** Exposes document and deadline data as JSON.
- **Django admin:** Provides tools to review and validate extracted eligibility rules.

### Technology

- **Backend:** Django
- **Database:** SQLite in development; PostgreSQL-compatible databases through `DATABASE_URL`
- **AI extraction:** Google Gemini through `google-genai`
- **Structured output validation:** Pydantic
- **Frontend:** Django templates and responsive CSS
- **Static file delivery:** WhiteNoise
- **Production server:** Gunicorn

---

## 2. How do I run it?

### Prerequisites

- Python 3.13 or a compatible Python version
- `pip`
- A Google Gemini API key for announcement extraction
- PostgreSQL only when using `DATABASE_URL` in a hosted environment

### Local setup

From the repository root:

```powershell
cd .\campuspilot

python -m venv .venv
.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create a `.env` file inside the `campuspilot` directory:

```dotenv
DJANGO_SECRET_KEY=replace-with-a-long-random-secret
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
GEMINI_API_KEY=replace-with-your-gemini-api-key

# Optional: omit this to use db.sqlite3
# DATABASE_URL=postgresql://user:password@host:5432/database
```

Initialize and start the application:

```powershell
python manage.py migrate
python manage.py runserver
```

Open <http://127.0.0.1:8000/>.

### Environment variables

| Variable | Required | Purpose |
|---|---:|---|
| `DJANGO_SECRET_KEY` | Yes | Django signing and security key |
| `GEMINI_API_KEY` | For uploads | Authenticates Gemini document extraction |
| `DEBUG` | No | Set to `True` locally; defaults to `True` |
| `ALLOWED_HOSTS` | No | Comma-separated hosts; defaults to `127.0.0.1,localhost` |
| `DATABASE_URL` | No | Uses SQLite when omitted |
| `RENDER_EXTERNAL_HOSTNAME` | Hosting only | Adds the Render hostname to `ALLOWED_HOSTS` |
| `campusPilot_claude_api_key` | For Claude comparison | Optional key used by the standalone Claude extractor comparison |

### Create an administrator

```powershell
python manage.py createsuperuser
```

Then open <http://127.0.0.1:8000/admin/>.

### Run tests

```powershell
python manage.py test myapp
```

### Production build

The included build script installs dependencies, collects static assets, and applies migrations:

```bash
./build.sh
```

The intended production entry process is Gunicorn:

```bash
gunicorn campuspilot.wsgi:application
```

In production, set `DEBUG=False`, configure `ALLOWED_HOSTS`, provide `DJANGO_SECRET_KEY`, and provide a persistent `DATABASE_URL`. Static assets are handled through WhiteNoise.

---

## 3. How does it work?

### Request flow

```text
Student upload
      |
      v
DocumentUpload validation
      |
      v
PDF/image -> Gemini structured extraction
      |
      v
Pydantic validation
      |
      v
CampusDocument + dates + actions + sections + eligibility
      |
      v
Profile filtering + deadline intelligence + private student state
      |
      v
Dashboard, document pages, and JSON APIs
```

### Extraction and persistence

1. `AnnouncementUploadForm` accepts PDF, JPEG, PNG, and WEBP files up to 10 MB.
2. It checks the file signature and extension before saving a `DocumentUpload`.
3. The Gemini extractor asks for a structured Pydantic-compatible response.
4. The app creates or updates shared document models in a database transaction.
5. Failed uploads retain an actionable error message and can be retried.

### Eligibility filtering

Extracted eligibility is stored as alternatives joined with `OR` and conditions joined with `AND`.

- **MATCH:** The notice is eligible for the student.
- **MISMATCH:** The notice does not match the student's profile.
- **UNKNOWN:** Required profile data is missing or the score type does not match.
- **AMBIGUOUS / not reviewed:** The notice remains visible rather than being silently filtered.

This fail-open behavior prevents uncertain extraction rules from disappearing automatically.

### Personal data

The shared notice models remain the same for every student. Personal state is layered on separately through:

- `StudentActionState`
- `StudentDateState`
- `StudentDocumentState`
- `StudentPlanItem`
- `StudentProfile`

---

## 4. What's inside?

```text
campuspilot/
├── manage.py
├── requirements.txt
├── build.sh
├── db.sqlite3                 # Local SQLite database, ignored by Git
├── campuspilot/
│   ├── settings.py            # Environment, database, static, and security settings
│   ├── urls.py                # Page, account, personal-action, and API routes
│   ├── wsgi.py
│   └── asgi.py
└── myapp/
    ├── admin.py               # Eligibility and profile admin configuration
    ├── forms.py               # Auth, profile, upload, and plan forms
    ├── models.py              # Notice, eligibility, profile, and personal-state models
    ├── views.py               # Dashboard, documents, APIs, and account workflows
    ├── tests.py               # Django test suite
    ├── management/commands/
    │   ├── import_campus_document.py
    │   └── normalize_deadline_dates.py
    ├── migrations/
    ├── services/
    │   ├── document_extractor.py
    │   ├── eligibility.py
    │   ├── deadlines.py
    │   ├── plan_builder.py
    │   └── test.py
    ├── templates/myapp/
    └── static/myapp/css/
```

Uploaded source files are stored under `media/announcements/<year>/<month>/` and are removed after a successful extraction to avoid retaining duplicates.

---

## 5. How do I use it?

### 1. Create an account

Sign up with an email address and password, or sign in from `/accounts/login/`.

### 2. Complete the student profile

Open **My profile** and provide the required details:

- Full name
- Institution name
- Course
- Department
- Current year
- Current semester

The profile unlocks the personalized dashboard and notice filtering.

### 3. Upload an announcement

Open **Add announcement**, choose a PDF or supported image, and submit it. The app validates the file, processes it with Gemini, and opens the dashboard when extraction succeeds.

### 4. Review documents

Use **Documents** to open a notice and inspect:

- Summary
- Dates
- Required actions
- Structured sections
- Source document metadata

### 5. Manage personal progress

Signed-in students can:

- Mark extracted actions complete or restore them
- Hide or restore dates
- Hide notices from their library
- Save, edit, or remove custom plan items
- Save AI-suggested actions with their own target date

### 6. Import extracted JSON

Import a previously extracted CampusPilot JSON document with:

```powershell
python manage.py import_campus_document path\to\document.json
```

Normalize full calendar dates already stored in the database with:

```powershell
python manage.py normalize_deadline_dates
```

---

## 6. What data goes in and comes out?

### Accepted uploads

| Input | Maximum size | Validation |
|---|---:|---|
| PDF | 10 MB | Extension and `%PDF-` signature |
| JPEG | 10 MB | Extension and JPEG signature |
| PNG | 10 MB | Extension and PNG signature |
| WEBP | 10 MB | Extension, RIFF header, and WEBP marker |

### Extracted notice shape

```json
{
  "source_file": "semester-notice.pdf",
  "document_type": "Academic Notice",
  "title": "Semester Examination Registration",
  "summary": "Students must register and pay fees before the stated deadline.",
  "dates": [
    {
      "description": "Last date for registration",
      "date": "15 March 2027"
    }
  ],
  "instructions": [
    "Submit the examination registration form.",
    "Pay the required fee through the student portal."
  ],
  "sections": [
    {
      "heading": "Important information",
      "content": "Carry your registration receipt."
    }
  ],
  "eligibility": {
    "status": "candidate",
    "alternatives": [
      {
        "conditions": [
          {
            "field": "current_year",
            "operator": "gte",
            "value": "2",
            "evidence": "Eligible for students in second year and above",
            "confidence": 0.95
          }
        ]
      }
    ],
    "ambiguity_notes": []
  }
}
```

The `import_campus_document` command uses a compatible JSON shape; it requires `source_file`, `document_type`, `title`, `summary`, `dates`, `instructions`, and `sections`.

### Public read-only API endpoints

| Endpoint | Output |
|---|---|
| `/api/documents/` | Filtered document list with dates, actions, and sections |
| `/api/documents/<id>/` | Full details for one filtered document |
| `/api/deadlines/` | Filtered normalized deadlines with urgency metadata |

The document and deadline payloads do not expose private completion or plan state.

---

## 7. How do I train/evaluate it?

CampusPilot does not train a local machine-learning model. Its AI behavior is powered by Gemini structured extraction, and the relevant evaluation workflow is to compare extraction quality and run the Django test suite.

### Run automated tests

```powershell
python manage.py test myapp
```

The suite covers models, eligibility alternatives and mismatches, profile filtering, deadlines, page workflows, upload validation, retry behavior, extraction failures, APIs, plans, and profile forms.

### Compare Gemini and Claude extraction

The repository includes a standalone comparison runner and a Claude extractor module. Run it from the services directory:

```powershell
cd .\myapp\services
python test.py C:\path\to\announcement.pdf
```

Save both raw outputs:

```powershell
python test.py C:\path\to\announcement.pdf --save-json comparison.json
```

To initialize Django models while running the comparison:

```powershell
python test.py C:\path\to\announcement.pdf --settings campuspilot.settings
```

The runner displays Gemini and Claude results side by side and reports success, latency, and errors.

### Evaluate extraction manually

For each notice, review:

1. Whether the title and document type are correct
2. Whether every date is explicit or clearly inferred
3. Whether instructions are complete and actionable
4. Whether section content is not duplicated or invented
5. Whether eligibility status is `candidate`, `ambiguous`, or `no_criteria`
6. Whether every eligibility condition has direct source evidence
7. Whether dates without exact calendar values remain text-only

Ambiguous or unsupported eligibility must not be converted into a strict filter.

---

## 8. How do I fix problems?

### `DJANGO_SECRET_KEY` is missing

Set `DJANGO_SECRET_KEY` in `.env`, or Django will start with an invalid secret configuration.

### Upload processing says the service is unavailable

Check that `GEMINI_API_KEY` is set and valid. Restart the server after changing `.env`.

### A file is rejected

Use a PDF, JPEG, PNG, or WEBP that is 10 MB or smaller. The extension must match the actual file signature.

### Extraction succeeds but the dashboard is not visible

Complete all required profile fields. The application redirects authenticated users with incomplete required profile data to `/profile/`.

### Database connection or migration errors

For local development, remove `DATABASE_URL` temporarily to use `db.sqlite3`, then run:

```powershell
python manage.py migrate
```

For hosted PostgreSQL, verify that `DATABASE_URL` is a valid database URL and that network access is allowed.

### Static assets are missing in production

Run:

```bash
python manage.py collectstatic --no-input
```

Ensure the server uses the Django/WhiteNoise configuration and has write access during the build step.

### CSRF or HTTPS errors

Local development should use `DEBUG=True`. In production, set HTTPS correctly, configure `ALLOWED_HOSTS`, and leave Django behind a proxy configuration that forwards the original scheme.

---

## 9. Where can I learn more?

- [Django documentation](https://docs.djangoproject.com/)
- [Google Gen AI SDK documentation](https://googleapis.github.io/python-genai/)
- [Pydantic documentation](https://docs.pydantic.dev/)
- [WhiteNoise documentation](https://whitenoise.readthedocs.io/)
- [Gunicorn documentation](https://docs.gunicorn.org/)
- [Render documentation](https://render.com/docs)

Project-specific implementation areas:

- [CampusPilot URL routes](campuspilot/campuspilot/urls.py)
- [Application models](campuspilot/myapp/models.py)
- [Document extractor](campuspilot/myapp/services/document_extractor.py)
- [Eligibility engine](campuspilot/myapp/services/eligibility.py)
- [Deadline intelligence](campuspilot/myapp/services/deadlines.py)

---

## 10. What should I do next?

### Suggested development steps

- Add richer automated coverage for hosted database behavior
- Add notification or scheduled reminder delivery
- Move failed and retried uploads to an asynchronous task queue
- Integrate institute-maintained student and announcement data
- Add mobile application support
- Add institution and notice source verification
- Move provider API configuration and prompt versions into explicit settings
- Conduct student usability testing and collect feedback

### Contribute

1. Create a focused branch from the latest default branch.
2. Keep model, view, form, template, service, migration, and test changes coherent.
3. Add or update migrations with:

   ```powershell
   python manage.py makemigrations
   python manage.py migrate
   ```

4. Run focused tests, then the full `myapp` suite.
5. Never commit `.env`, API keys, database files, uploaded media, or personal profile data.
