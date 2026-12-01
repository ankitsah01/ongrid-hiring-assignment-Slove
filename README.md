## Assignment submission guidelines

1. Find **atleast 5 issues** in the code base (Frontend and/or Backend)
2. Record a video sharing your screen and turning on your video to explain how did you go about solving the assignment.
3. Submit this form - https://forms.gle/AK9U6VjnuDFRS7R36


### Evaluation Criteria
- How have you reached at the bugs?
- Quality of your solutions
- After resolving all the bugs, the dashboard should look something like this - https://drive.google.com/file/d/1s07a-L_rAT8OgFg28D3gp-stxJJUHdd2/view?usp=sharing


## Expense tracker (assignment)

Flask API + React (Vite). MySQL for data.

Setup details are intentionally minimal — get the backend and frontend running, fix what breaks, and wire the app end-to-end.

- **backend/** — Flask application  
- **frontend/** — React application  

Setup the database and environment variables to connect.

---

## Setup Instructions

### 1. Database (MySQL)
Run [backend/schema.sql](backend/schema.sql) in your MySQL server to create the `expense_tracker` database and tables (`category`, `expense`).

Configure environment variables in `backend/.env` (see `backend/.env.example`):
```env
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=
MYSQL_DATABASE=expense_tracker
```

### 2. Backend (Flask)
```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```
Backend runs on `http://127.0.0.1:5001`.

### 3. Frontend (React + Vite)
```bash
cd frontend
npm install
npm run dev
```
Frontend runs on `http://localhost:5173` (proxying `/api` to `http://127.0.0.1:5001`).

---

## Issues Found & Fixed

### Backend (`backend/`)
1. **Pagination offset (`app.py`)**: Fixed `offset = page * per_page` to `(page - 1) * per_page` (1-indexed pages) and clamped `page` / `per_page` to `>= 1`.
2. **Soft-deleted expenses (`app.py`)**: Added `Expense.is_deleted == 0` filter to `/api/expenses` query and `total` count so deleted expenses do not appear.
3. **Category deletion foreign key error (`app.py`, `models.py`, `schema.sql`)**: Deleted associated expenses before deleting the category and added `ON DELETE CASCADE` to `expense.category_id`.
4. **Amount type & input validation (`models.py`, `schema.sql`, `app.py`)**: Changed `amount` from `String(32)` / `VARCHAR(32)` to `Numeric(10, 2)` / `DECIMAL(10, 2)` and added validation for `category_id`, positive finite `amount`, `expense_date`, `year`, and `month`.

### Frontend (`frontend/src/App.jsx`)
5. **Monthly trend chart crash**: Updated `loadTrend` to read `data.trend_rows` (`period`, `spend`) instead of `data.monthly_series` (`month`, `total`) and added HTTP status checking.
6. **Monthly reporting chart empty**: Changed `<Bar dataKey="value" />` to `<Bar dataKey="amt" />` to match `category_totals_for_chart`.
7. **String concatenation in page total**: Converted `e.amount` with `Number(e.amount)` before summing and formatted with `.toFixed(2)`.
8. **Pagination total pages**: Fixed `Math.floor(total / perPage)` to `Math.ceil(total / perPage)` so the last partial page is reachable.