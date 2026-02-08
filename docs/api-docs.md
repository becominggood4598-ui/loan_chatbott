# API Documentation

## Endpoint

POST /chat

---

## Request Body

{
  "income": number,
  "loan": number,
  "tenure": number,
  "cibil": number
}

---

## Response

{
  "emi": number,
  "foir": number,
  "lti": number,
  "status": "Approved" or "Rejected",
  "risk": number,
  "reply": string
}
    