# System Architecture

## High-Level Flow

User → Frontend → FastAPI Backend → Loan Engine → AI Explanation → Response

---

## Components

### 1. Frontend
- Chat-based UI
- Animated robot
- Collects structured input

### 2. Backend (FastAPI)
- Handles API requests
- Performs financial calculations
- Determines loan status

### 3. Loan Underwriting Engine
- Deterministic logic
- Risk score calculation
- FOIR and LTI evaluation

### 4. AI Layer (Groq LLM)
- Generates explanation
- Does not influence financial decision
