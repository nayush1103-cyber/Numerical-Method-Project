# Algorithm Convergence Visualizer

An interactive full-stack web application for visualizing and comparing numerical root-finding algorithms.

## Features

- **5 Numerical Methods**: Bisection, Newton-Raphson, Secant, False Position, Fixed Point Iteration
- **Real-time Plots**: Function curve with root markers, semi-log convergence charts
- **Step-by-Step Animation**: Walk through each iteration manually or auto-play
- **Method Comparison**: Side-by-side convergence charts + comparison table
- **Session Save/Load**: Persist your analysis configurations
- **CSV Export**: Download comparison results
- **Dark/Light Theme**

## Project Structure

```
algorithm-convergence-visualizer/
├── backend/
│   ├── app.py                 # Flask REST API
│   ├── numerical_methods.py   # All 5 algorithms
│   ├── function_parser.py     # Safe expression parser
│   ├── config.py              # Settings
│   └── requirements.txt
├── frontend/
│   └── index.html             # Single-file React-free dashboard
├── tests/
│   └── test_methods.py        # 27 unit tests (100% passing)
├── data/
│   └── saved_sessions/        # JSON session storage
└── README.md
```

## Quick Start

### 1. Backend

```bash
cd backend
pip install -r requirements.txt
python app.py
# Server starts at http://localhost:5000
```

### 2. Frontend

Open `frontend/index.html` in any modern browser.  
*(No build step required — pure HTML/CSS/JS with Plotly CDN)*

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| GET | `/api/examples` | Pre-defined example functions |
| POST | `/api/plot_data` | Function curve data for plotting |
| POST | `/api/compute` | Run a single numerical method |
| POST | `/api/compute/all` | Run all 5 methods (comparison) |
| GET | `/api/sessions` | List saved sessions |
| POST | `/api/sessions` | Save a session |
| GET | `/api/sessions/<id>` | Load a session |
| DELETE | `/api/sessions/<id>` | Delete a session |

### POST `/api/compute` — Example

```json
{
  "method":   "bisection",
  "expr":     "x**2 - 4",
  "a":        -5,
  "b":         5,
  "tol":      1e-6,
  "max_iter": 100
}
```

**Response:**
```json
{
  "success": true,
  "result": {
    "method": "bisection",
    "root": 1.9999998807907104,
    "iterations": [...],
    "errors": [...],
    "num_iterations": 23,
    "final_error": 1.19e-7,
    "convergence_rate": 1.0,
    "exec_time_ms": 0.26,
    "converged": true
  }
}
```

## Supported Functions

| Expression | Roots |
|------------|-------|
| `x**2 - 4` | ±2 |
| `x**3 - x - 2` | ≈ 1.521 |
| `sin(x)` | 0, π, 2π, … |
| `exp(x) - 3*x` | ≈ 0.619, 1.512 |
| `cos(x) - x` | ≈ 0.739 |
| `log(x) - 1` | e ≈ 2.718 |

Supported math: `sin`, `cos`, `tan`, `exp`, `log`, `log10`, `sqrt`, `abs`, `pi`, `e`, `**`, `^`

## Running Tests

```bash
cd algorithm-convergence-visualizer
python -m pytest tests/ -v
# 27 passed ✓
```

## Method Parameters

| Method | Required Params |
|--------|----------------|
| Bisection | `a`, `b` (bracket interval, f(a)·f(b) < 0) |
| Newton-Raphson | `x0` (initial guess) |
| Secant | `x0`, `x1` (two initial points) |
| False Position | `a`, `b` (bracket interval) |
| Fixed Point | `x0` (initial guess, g(x) auto-derived) |
