<div align="center">

<h1>TAYSIR | تيسير</h1>

<p><b>An accessibility platform that helps people with disabilities find, reach, and report on accessible parking in Al Baha, Saudi Arabia.</b></p>

<p>
<img src="https://img.shields.io/badge/FlutterFlow-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Mapbox-000000?style=for-the-badge&logo=mapbox&logoColor=white" />
<img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
</p>

<p>
<a href="#overview">Overview</a> ·
<a href="#key-features">Features</a> ·
<a href="#architecture">Architecture</a> ·
<a href="#security-design">Security</a> ·
<a href="#my-contributions">My Role</a> ·
<a href="#team">Team</a>
</p>

<sub>Graduation Project · B.Sc. Information Technology · University of Al Baha · Supervised by Dr. Najib Ben Aoun</sub>

</div>

---

## Overview

Accessible parking exists, but people who need it still struggle to use it. The nearest spot is often taken, others are far from the entrance, and some are too narrow or have no ramp. When a spot is misused, there is no simple way to report it.

International apps solve parts of this, but **none of them work in Saudi Arabia or support Arabic**. TAYSIR fills that gap with one bilingual app that connects four groups: people with disabilities, local businesses, the authorities responsible for parking, and system administrators.

<div align="center">
<img src="screenshots/user-app.png" alt="TAYSIR user screens" width="100%" />
</div>

## Highlights

- **Multi-role platform:** four separate roles (user, vendor, competent authority, admin), each with its own permissions and interface.
- **Location-aware:** GPS-based search for nearby accessible parking, with Mapbox routes and time estimates.
- **Evidence-based reporting:** users report blocked or unusable spots with a photo and a precise location, which are sent to the responsible authority.
- **Bilingual:** every screen is available in Arabic and English.
- **Validated by research:** requirements came from a user survey, a feasibility study (economic, technical, operational, and scheduling), and a feature comparison against four international apps.

## Key Features

| Person with a disability | Vendor | Competent authority | Admin |
|---|---|---|---|
| Map of accessible parking spots | Store profile with location | Receive issue reports | Manage users and roles |
| Directions and arrival time | List of accessibility services | Respond to and resolve reports | Review all stores and ads |
| Add a new parking spot | Publish ads, offers, and events | | Review submitted reports |
| Report issues with photo evidence | Edit or delete ads | | System settings |
| Browse offers and nearby stores | Read user feedback | | |

<div align="center">
<img src="screenshots/vendor-admin.png" alt="TAYSIR vendor and admin screens" width="100%" />
<br/><sub>Vendor screens (orange) and admin screens (maroon)</sub>
</div>

### Why TAYSIR? Comparison with existing apps

| Capability | WheelMate | Parking Mobility | Blue Badge | Accessaloo | **TAYSIR** |
|---|:-:|:-:|:-:|:-:|:-:|
| Accessible parking map | ✅ | ✅ | ✅ | ❌ | ✅ |
| Issue reporting | ❌ | ✅ | ❌ | ❌ | ✅ |
| Offers and events from local businesses | ❌ | ❌ | ❌ | ❌ | ✅ |
| Arabic support | ❌ | ❌ | ❌ | ❌ | ✅ |
| Available in Saudi Arabia | ❌ | ❌ | ❌ | ❌ | ✅ |

## Architecture

```mermaid
flowchart LR
    subgraph Clients["TAYSIR Mobile App (FlutterFlow)"]
        U[Person with Disability]
        V[Vendor]
        CA[Competent Authority]
        A[Admin]
    end

    subgraph Backend["Supabase Backend"]
        AUTH[Authentication]
        DB[(PostgreSQL)]
        ST[Storage<br/>photos and evidence]
    end

    MAP[Mapbox API<br/>maps and routing]

    U & V & CA & A --> AUTH
    AUTH --> DB
    Clients <-->|read / write| DB
    Clients -->|upload| ST
    Clients <-->|GPS and routes| MAP
```

### Data Model

The data model is built around a single `User` entity. Each role inherits from it one-to-one, so all accounts are authenticated the same way while permissions depend on the role.

```mermaid
erDiagram
    USER ||--o{ PARKING_SPOT : adds
    USER ||--o{ REPORT : submits
    USER ||--o{ STORE : owns
    USER ||--o{ FEEDBACK : writes
    STORE ||--o{ ANNOUNCEMENT : publishes
    STORE ||--o{ FEEDBACK : receives
    PARKING_SPOT |o--o{ REPORT : "linked to"

    USER {
        uuid userID PK
        string fullName
        string email
        string phoneNumber
        enum role "PWD | Vendor | Authority | Admin"
        timestamp createdAt
    }
    PARKING_SPOT {
        uuid spotID PK
        float latitude
        float longitude
        string status
        uuid addedByUserID FK
    }
    REPORT {
        uuid reportID PK
        uuid createdByUserID FK
        uuid parkingSpotID FK "nullable"
        string description
        string photoURL
        float lat_lng
        string status
    }
    STORE {
        uuid storeID PK
        uuid ownerID FK
        string name
        string accessibilitySvcs
        float lat_lng
        string status
    }
    ANNOUNCEMENT {
        uuid announcementID PK
        uuid storeID FK
        string title
        string category
        timestamp startDateTime
        timestamp endDateTime
    }
    FEEDBACK {
        uuid feedbackID PK
        uuid fromUserID FK
        uuid storeID FK
        string type
        string content
    }
```

<details>
<summary><b>Full UML documentation (use case, class, and sequence diagrams)</b></summary>

<br/>

| Use case diagram | Class diagram |
|---|---|
| ![Use case](docs/use-case-diagram.png) | ![Class](docs/class-diagram.png) |

| System architecture | ER diagram |
|---|---|
| ![Architecture](docs/system-architecture.png) | ![ER](docs/er-diagram.png) |

</details>

## Security Design

TAYSIR stores **location data** and **information about users' disabilities**, both of which are sensitive personal data. Security and privacy were therefore treated as design requirements from the start.

| Area | Approach |
|---|---|
| **Authentication** | Centralized authentication through Supabase Auth for all four roles |
| **Authorization** | Role-based access control: every action is tied to a role, and admin and authority functions are not exposed to regular users |
| **Data minimization** | The app collects only what each feature needs: location for nearby parking, email for login, and the reports users submit |
| **Data sharing** | No third-party sharing. Report data goes only to the competent authority responsible for resolving it |
| **Transparency** | A built-in privacy policy explains what is collected and why, for both users and vendors |
| **Input handling** | Reports and feedback go through moderated statuses before an authority or admin acts on them |

The full threat model for the app, covering its attack surface, the main risks, and their mitigations, is in [`docs/THREAT-MODEL.md`](docs/THREAT-MODEL.md).

## My Contributions

**Anas Al-Maymuni**, Backend and Database Lead

- **Database design:** designed the relational schema (users, role inheritance, parking spots, reports, stores, announcements, and feedback) and its relationships.
- **Access control:** implemented the four-role permission model so each role can only see and change what it is responsible for.
- **Backend integration:** connected the FlutterFlow app to Supabase for authentication, data, and photo storage.
- **Maps and location:** integrated the Mapbox API for GPS-based parking search, live routes, and arrival times.
- **Analysis and design:** contributed to the requirements, the UML diagrams, and the security and privacy requirements.

**Skills demonstrated:** `Database Design` `SQL / PostgreSQL` `Access Control (RBAC)` `Application Security` `Privacy by Design` `API Integration` `Mobile Development` `System Analysis (UML)` `Teamwork`

## Methodology

1. **Research:** surveyed potential users in Al Baha, who asked for simplicity, Arabic and English support, and local offers.
2. **Feasibility study:** assessed the project's economic, technical, operational, and scheduling feasibility.
3. **Requirements:** defined functional, non-functional, domain (accessibility standards, privacy, and parking regulations), and product requirements.
4. **Design:** produced use case, sequence, activity, class, and ER diagrams.
5. **Build and test:** developed and tested the first working version across all four roles.

## Roadmap

- [ ] Integrate with government systems (municipality and traffic) so reports go directly to the right authority
- [ ] Expand coverage beyond Al Baha
- [ ] Add Urdu support, which survey respondents requested
- [ ] Add real-time availability for parking spots

## Team

Developed by five Information Technology students at the University of Al Baha:

**Anas Al-Maymuni** (Backend and Database Lead) · Turki Shwati · Sohil Alzahrani · Abdulaziz Alzahrani · Emad Alghamdi

Supervised by **Dr. Najib Ben Aoun**

---

<div align="center">

**Anas Al-Maymuni** · Cybersecurity and IT Specialist

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/anas-almaymuni)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:almaymunianas@gmail.com)

</div>
