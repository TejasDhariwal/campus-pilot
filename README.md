# CampusPilot
Your go to place for all the college and school mess for assignments and deadlines.

## Overview
1. Come up with any college/school notification and upload it here.
2. We process it and extract what matters.
3. And finally we provide you with deadlines and custom plans to let you don't miss on them.

## Tech Stack
1. Python
2. Django
3. HTML
4. CSS
5. JS
6. GEMINI api key


## Installation

1. Clone the repository:
```bash
git clone https://github.com/TejasDhariwal/campus-pilot.git
cd campus-pilot
```

2. Create a virtual environment:
```bash
python -m venv venv
```

3. Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/macOS:**
```bash
source venv/bin/activate
```

4. Install dependencies:
```bash
pip install -r requirements.txt
```

5. Create .env file in root directory and add the following variables: 
- DJANGO_SECRET_KEY: add your own
- GEMINI_API_KEY: create one and add it here
- DEBUG=True
- ALLOWED_HOSTS=127.0.0.1,localhost

6. Apply database migrations:
```bash
python manage.py migrate
```

7. Start the development server:
```bash
python manage.py runserver
```

8. Open http://127.0.0.1:8000/ in your browser.


