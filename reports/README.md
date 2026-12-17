# API Security Risk Analysis Report

## 1. Project Overview
This project analyzes API behavior using OWASP crAPI, an intentionally vulnerable API security lab hosted locally.

## 2. Tools Used
- OWASP crAPI
- Docker Desktop
- Postman
- GitHub

## 3. Testing Environment
Target: http://localhost:8888
Environment: Localhost
Testing Type: Educational API Security Analysis

## 4. API Testing Results

| API Endpoint | Method | Result |
|---|---|---|
| /identity/api/auth/login | POST | Login successful |
| /identity/api/auth/verify | POST | Valid JWT token |
| /identity/api/auth/forget-password | POST | HTTP 200, OTP sent |
| /identity/api/auth/signup | POST | Request structure reviewed |

## 5. Observations
- Login API successfully authenticated the test account.
- JWT verification returned a valid token.
- Forgot Password API returned HTTP 200.
- Signup API request structure was reviewed.

## 6. Security Recommendations
- Use secure authentication mechanisms.
- Protect JWT tokens.
- Apply rate limiting to authentication endpoints.
- Avoid exposing sensitive information in API responses.
- Validate user inputs.
- Use secure password reset procedures.

## 7. Conclusion
The project provided practical experience in API request handling, authentication, JWT validation, and API response analysis using a local OWASP crAPI environment.

## 8. Limitations
Testing was performed only in a local educational environment. No production APIs were tested.
