# Spaced Repetition, Biomechanics & OWASP ASVS L2 Security — Klastos HS

## 1. Active Recall & Progressive Overload Mathematical Models

### Spaced Repetition Interval Progression
Given retention sequence $I = [1, 3, 7, 14, 30, \dots]$ (configurable per profile in `active_recall_intervals_days`), completing an atomic unit at step $k$ with recall grade $q \in \{\text{Fail}, \text{Hard}, \text{Good}, \text{Easy}\}$ updates step index $k'$:

$$k' = \begin{cases} 0 & \text{if } q = \text{Fail} \\ k & \text{if } q = \text{Hard} \\ k + 1 & \text{if } q = \text{Good} \\ k + 2 & \text{if } q = \text{Easy} \end{cases}$$

scheduling the next review at $t_{\text{next}} = t_{\text{now}} + I_{\min(k', |I|-1)}$.

### Biomechanical 1RM & Volume Tracking
For working set load $W$ and repetitions $r \in [1, 15]$, estimated one-rep maximum ($\widehat{\text{1RM}}$) and session volume ($V$) are tracked as:

$$\widehat{\text{1RM}}_{\text{Epley}} = W \left(1 + \frac{r}{30}\right), \qquad V_{\text{muscle}}(w) = \sum_{s \in \mathcal{S}_w} W_s \cdot r_s$$

highlighting progressive overload plateaus and automatically pre-filling target weights/reps for the next microcycle.

---

## 2. OWASP ASVS Level 2 Security Controls

| Control Domain | Implementation Detail |
| :--- | :--- |
| **Authentication & Session Hygiene** | `Argon2id` password hashing, brute-force rate limiting, `HttpOnly` + `Secure` + `SameSite` cookies behind TLS proxy, `Cache-Control: no-store, private` on all `/api/*` responses. |
| **Multi-Tenant Zero-IDOR** | Mandatory `Depends(require_authenticated_user)` injection; every SQL predicate binds `WHERE user_id = :auth_uid`, validated by cross-tenant adversarial tests (`User A` attempting read/write/delete on `User B` IDs -> `404/403`). |
| **Sandboxed PDF Generation** | Concurrency-capped (`asyncio.Semaphore`) headless renderer with network egress disabled, strict `15s` wall-clock timeout, and HTML sanitization blocking `file://`, `<script>`, and internal IP SSRF. |
| **Calendar `.ics` & Blueprint Safety** | `256-bit` CSPRNG `webcal://` tokens with instant rotation/revocation; `.ics` and `.klastos` JSON importers enforce strict schema bounds, size limits, and property-fuzzing resilience. |
| **GDPR Art. 17 & Art. 20** | Full self-service JSON data export and atomic cascading account deletion. |
