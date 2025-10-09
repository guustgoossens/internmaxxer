# Product Requirements Document: internmaxxer.com

## 1. Project Overview

- **Product Name:** internmaxxer.com
- **Goal:** To create an all-in-one platform for students to efficiently manage, discover, and optimize their internship application process, transforming the traditionally tedious and manual process into a streamlined, AI-assisted experience.
- **Target User:** University students and recent graduates actively seeking internships (maxxing out their intern applications).

## 2. Goals & Success Metrics

### 2.1. Product Goals

1. **Maximize Application Efficiency:** Reduce the time a user spends on administrative tasks (tracking, drafting, researching) by at least 50%.
2. **Improve Application Quality:** Provide high-quality, personalized, AI-generated drafts for emails and cover letters, ensuring all generated content is based on the **most relevant uploaded resume.**
3. **Increase Discovery:** Aggregate relevant, location-specific internship opportunities and contact information that users might not find through general job boards.

### 2.2. Key Performance Indicators (KPIs)

- **Active Users:** Monthly Active Users (MAU).
- **Application Conversion:** Percentage of scraped or manually added applications that reach the "Applied" or "Interview" status.
- **Feature Usage:** Daily/Weekly usage of the AI Drafting tool and Contact Finder.
- **Retention:** 30-day user retention rate after initial account creation.

## 3. User Journey & Experience

### 3.1. User Onboarding Flow

1. **Account Creation:** User signs up via **WorkOS**.
2. **Profile Setup:** User uploads existing *default* materials (**CV/Resume, Cover Letter**).
3. **Preference Prompt:** User provides a short, natural language prompt describing their internship goals (e.g., "I want a software engineering role in finance or tech in a major US city").
4. **AI Structured Generation (New Step):** System analyzes the user's prompt and default CV/Resume to generate a structured list of recommended Industries, Roles, Locations, and specific Companies (F07).
5. **Preference Selection (Updated):** User reviews the AI-generated options and confirms/selects their final desired **Industry, Role (Multiple Choice Selection), and Location Preference**.
6. **Initial Data Scraping:** The system uses confirmed preferences to immediately begin scraping relevant internship listings (F01).
7. **Dashboard Access:** User lands on the main dashboard populated with initial job data.

### 3.2. Core User Workflow

1. **Discover:** User reviews scraped jobs and adds new ones via link or text prompt (on-demand scraping).
2. **Prioritize:** User categorizes jobs (e.g., Tier A, B, C) to manage risk/interest.
3. **Apply (Preparation):**
    - **Document Upload:** User uploads a specific, tailored resume (PDF or DOCX) to the application record (F06).
    - For job listings: User generates a customized **Cover Letter** draft (F08).
    - For cold outreach: User uses the **Contact Finder** (via Perplexity API) to get contacts at the company and generates a **Cold Email** draft (F09).
4. **Track:** User updates the status of the application (To Apply, Applying, Applied, Interview, Rejected, Offer) within the dashboard.

## 4. Functional Requirements (Features)

### 4.1. Core Application Management (The Dashboard)

| **ID** | **Feature** | **Description** |
| --- | --- | --- |
| **F01** | **Dynamic Job Scraping** | System scrapes the internet based on user preferences (industry, role, location) to populate the dashboard with available internships. |
| **F02** | **On-Demand Scraping** | Users can input a specific link or text prompt (e.g., "more finance internships in NYC") to trigger a targeted scrape. |
| **F03** | **Application Tracking Table** | A centralized, filterable table/dashboard showing all applications with essential fields (Company, Role, Status, Date Added, Last Activity, Priority Tier). |
| **F04** | **Priority Tiering** | Ability for users to assign Tiers (A, B, C) or 'Favorites' to organize their application strategy. |
| **F05** | **Status Updates** | Simple click-to-change status (e.g., *To Apply* -> *Applied* -> *Interview*). |
| **F06** | **Per-Application Resume Upload** | Ability to upload a specific, custom resume (PDF, DOCX) directly to an application record. This custom file will be prioritized by AI drafting. |

### 4.2. AI-Powered Application & Preference

| **ID** | **Feature** | **Description** | **API/Tool** |
| --- | --- | --- | --- |
| **F07** | **AI Preference Generator** | Generates a structured JSON output (see 5.3) of suggested Industries, Roles, Companies, and Locations based on user's short prompt and uploaded resume/materials for user selection. | Internal LLM Call (Structured Output) |
| **F08** | **AI Cover Letter Draft** | Generates a custom cover letter draft. It uses the application-specific resume (F06) if present, otherwise it falls back to the default user materials (F10). | Internal LLM Call |
| **F09** | **AI Cold Email Draft** | Generates a personalized cold email draft for outreach, leveraging the user's profile and the company contact (from F11). | Internal LLM Call |
| **F10** | **Existing Material Storage** | Secure storage and management of the user's *default* CV/Cover Letter/materials. | Convex DB |

### 4.3. Contact & Research

| **ID** | **Feature** | **Description** | **API/Tool** |
| --- | --- | --- | --- |
| **F11** | **People Search / Contact Finder** | For a given company, search for relevant contacts (e.g., recruiter, hiring manager) for cold emailing purposes. | **Perplexity API** |

## 5. Technical Specifications

### 5.1. Technology Stack

- **Frontend Framework:** Tanstack Start (React)
- **Backend / Database:** **Convex DB** (for real-time data and functions)
- **Hosting:** Vercel
- **Authentication:** **WorkOS**
- **Search/AI Grounding:** Perplexity API (for Contact Finder)
- **Design Tooling:** Lovable (used for design and component import)

### 5.2. Data Model (Convex DB Collections)

- **`users`:** Stores user profile data, preferences (Industry, Role, Location), and authentication linkage (WorkOS ID).
- **`applications`:** Stores individual application records, including `jobTitle`, `company`, `status`, `link`, `priorityTier`, `userId`, **and a field to store the file ID/pointer for the custom resume uploaded for this specific application (`customResumeFileId`).**
- **`materials`:** Stores the user's uploaded *default* CV/Cover Letter content for use in AI drafting (secure, user-specific documents).
- **`scraped_data`:** Temporary cache for raw scraped job listings before the user adds them to their `applications`.

### 5.3. AI Preference Generator Structured Output Schema (F07)

The AI Preference Generator (F07) must return a JSON object conforming to the following structure to ensure the frontend can easily display options for user selection.

```
{
  "type": "OBJECT",
  "properties": {
    "recommendedRoles": {
      "type": "ARRAY",
      "description": "Suggested internship positions/roles based on resume and prompt.",
      "items": { "type": "STRING" }
    },
    "recommendedIndustries": {
      "type": "ARRAY",
      "description": "Suggested industries/sectors matching the user's experience and goals.",
      "items": { "type": "STRING" }
    },
    "suggestedLocations": {
      "type": "ARRAY",
      "description": "Top geographical locations (city, state, country) relevant to the prompt and industry.",
      "items": { "type": "STRING" }
    },
    "targetCompanies": {
      "type": "ARRAY",
      "description": "Examples of specific companies that align with the user profile.",
      "items": { "type": "STRING" }
    }
  },
  "required": ["recommendedRoles", "recommendedIndustries", "suggestedLocations", "targetCompanies"]
}

```

## 6. Design & Branding

- **Design Style:** Friendly, approachable, and modern.
- **Aesthetic Inspiration:** Similar look and feel to **Mistral AI**'s clean and functional design.
- **User Interface:** Focus on a clean, centralized **Dashboard** that provides a clear overview of the application funnel.
- **Responsiveness:** Must be fully functional and aesthetically pleasing on all devices (mobile, tablet, desktop).