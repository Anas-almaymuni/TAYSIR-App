# TAYSIR: Threat Model

A security assessment of the TAYSIR architecture using the **STRIDE** methodology. It identifies the app's assets, entry points, and threats, and lists the controls that mitigate each threat.

> **Scope:** the TAYSIR Android app, the Supabase backend (Auth, PostgreSQL, and Storage), and the Mapbox integration.

---

## 1. Assets

| Asset | Sensitivity | Why it matters |
|---|---|---|
| Users' disability type and required services | **High** | Health-related personal data, protected under Saudi Arabia's Personal Data Protection Law (PDPL) |
| User location (GPS) | **High** | Could reveal home, routine, and movement patterns |
| Account credentials and sessions | **High** | Account takeover gives access to all of the above |
| Issue reports and photo evidence | Medium | May contain license plates, faces, or locations of third parties |
| Store and vendor data | Medium | Business contact details and locations |
| Admin and authority functions | **Critical** | Full control over users, stores, ads, and reports |

## 2. Trust Boundaries and Entry Points

```mermaid
flowchart LR
    subgraph Untrusted["Untrusted: user device"]
        APP[TAYSIR App]
    end
    subgraph Trusted["Trusted: backend"]
        AUTH[Supabase Auth]
        API[Supabase REST API]
        DB[(PostgreSQL)]
        ST[Storage]
    end
    EXT[Mapbox API]

    APP -- "TB1: login" --> AUTH
    APP -- "TB2: data requests" --> API
    API --> DB
    APP -- "TB3: file uploads" --> ST
    APP -- "TB4: map requests" --> EXT
```

**Key assumption:** the mobile app runs on a device the attacker controls. Any check done only in the app can be bypassed, so **every authorization decision must be enforced on the backend**.

## 3. STRIDE Analysis

| # | Category | Threat | Impact | Mitigation |
|---|---|---|---|---|
| T1 | **Spoofing** | Credential stuffing or brute force on login | Account takeover | Supabase Auth rate limiting, a strong password policy, and optional email verification |
| T2 | **Spoofing** | A user registers as a vendor or an authority to gain extra privileges | Privilege escalation | Vendor and authority roles are assigned or approved by an admin, never set by the client at sign-up |
| T3 | **Tampering** | A user changes the `role` field in their own profile through the API | Becomes an admin | Row Level Security (RLS) policies block users from updating the `role` column; only admins can |
| T4 | **Tampering** | A vendor edits or deletes another vendor's store or ads | Data integrity loss | RLS: `UPDATE`/`DELETE` only where `ownerID = auth.uid()` |
| T5 | **Tampering** | Fake parking spots added to the map | Users are sent to spots that don't exist | New spots start as `pending` and become visible only after review |
| T6 | **Repudiation** | A user denies submitting an abusive report | No accountability | Every report stores `createdByUserID` and `createdAt`; records are archived, not deleted |
| T7 | **Information disclosure** | A user queries other users' disability data or location | Privacy breach and PDPL violation | RLS: users can read only their own profile; authorities see report data only |
| T8 | **Information disclosure** | Public storage bucket exposes report photos | Third-party faces and plates are leaked | Private bucket with signed, short-lived URLs |
| T9 | **Information disclosure** | API keys (Supabase service key, Mapbox token) hardcoded in the APK | Full database access if the service key leaks | Only the `anon` key ships in the app (it's safe when RLS is enabled); the Mapbox token is URL-restricted; no secrets in the repository |
| T10 | **Denial of service** | Mass report or upload spam | Storage costs grow and authorities are flooded | Per-user rate limits, file type and size validation (images only, max size) |
| T11 | **Elevation of privilege** | Admin screens hidden in the UI but reachable through the API | Full system control | Admin actions are enforced through RLS and role checks on the server, not by hiding buttons |

## 4. Risk Summary

| Risk level | Threats |
|---|---|
| 🔴 Critical | T3, T9, T11: these lead to full privilege escalation or data exposure |
| 🟠 High | T2, T7, T8: these expose sensitive personal data |
| 🟡 Medium | T1, T4, T5, T10 |
| 🟢 Low | T6 |

**Top priority:** enforce authorization in the database (RLS) rather than in the app. A FlutterFlow + Supabase app without RLS is exposed to anyone holding the public `anon` key, and that key ships inside every copy of the APK.

## 5. Example RLS Policies

```sql
-- Helper: read the caller's role without triggering RLS recursion
create function public.my_role() returns text
  language sql security definer stable set search_path = public
  as $$ select role from users where user_id = auth.uid() $$;

-- Users can read and update only their own profile
create policy "own_profile_read" on users
  for select using (auth.uid() = user_id);

-- Users cannot change their own role
create policy "own_profile_update" on users
  for update using (auth.uid() = user_id)
  with check (role = public.my_role());

-- Vendors manage only their own stores
create policy "vendor_own_store" on stores
  for all using (auth.uid() = owner_id);

-- Only admins can manage all stores
create policy "admin_all_stores" on stores
  for all using (public.my_role() = 'admin');
```

## 6. Compliance Considerations

- **PDPL (Saudi Personal Data Protection Law):** disability information is sensitive data. It requires explicit consent, data minimization, and the ability to delete an account.
- **NCA Essential Cybersecurity Controls (ECC):** relevant if TAYSIR is integrated with government systems, as planned in the roadmap.
- **OWASP Mobile Top 10 (2024):** the relevant categories are M1 Improper Credential Usage (T9), M3 Insecure Authentication/Authorization (T1–T3, T11), and M9 Insecure Data Storage (T8).

---

<sub>Author: Anas Al-Maymuni</sub>
