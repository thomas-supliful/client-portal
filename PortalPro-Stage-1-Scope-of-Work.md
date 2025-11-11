# PortalPro - Stage 1 Scope of Work
## Single-Agency MVP Development

*Version: 1.3*
*Last Updated: January 2025*

---

## Executive Summary

This document defines the technical scope of work for Stage 1 development of PortalPro - a client portal platform designed to deliver exceptional client experiences for agencies. Stage 1 focuses on building a functional MVP for single-agency use, specifically tailored for the founding agency to service their own clients without the complexity of multi-agency user management or permissions systems.

**Key Architecture Decisions:**
- Each client receives a unique portal URL (path-based routing: portal.storespark.co/client-name)
- Admin panel accessed at portal.storespark.co/admin
- Google OAuth for admin authentication
- Magic links for client authentication (1-hour login, 24-hour invite, single-use)
- Sliding session expiry (no expiry warnings to users)
- Timezone-aware (client timezone in portal, agency timezone in admin) using Luxon
- One-way sync from Linear (1:1 project mapping, NO comment syncing)
- Email only for magic links and invites (no other notifications yet)
- No search functionality in Stage 1

### Stage 1 Objectives
1. Build a production-ready client portal for a single agency
2. Enable the agency owner to manage multiple clients efficiently
3. Deliver a professional, branded client experience
4. Establish the technical foundation for future multi-agency expansion

### What's Included in Stage 1
✅ Client-facing dashboard and portal with left-side vertical navigation
✅ Unique portal URL per client (path-based: portal.storespark.co/client-name)
✅ Agency admin panel at portal.storespark.co/admin (left-side navigation)
✅ Google OAuth for admin authentication (Sign in with Google)
✅ Magic link authentication for clients (1-hour login, 24-hour invite, single-use)
✅ Sliding session expiry (admin 30-day, client 7-day, no warnings)
✅ File management with bulk upload (up to 10 files, duplicate detection, 30-day recycle bin)
✅ Supported file types: PDF, JPEG, PNG, Word, Excel, ZIP, TXT, CSV, Markdown
✅ Linear integration for task and project sync (1:1 mapping, labels/tags only, NO comments)
✅ Project updates feed system (project-level and client-level)
✅ Rich text editor with medium formatting, images, videos, GIFs, YouTube embeds
✅ Activity log for admin actions (kept forever, includes reads and errors)
✅ Client notes (private, admin-only, no character limit, simpler rich text)
✅ Timezone awareness using Luxon (client and agency timezones)
✅ PDF preview (native browser viewer), no image lightbox in Stage 1
✅ Confirmation dialogs and empty states
✅ Custom 404 and 500 error pages
✅ Pagination (selectable: 10, 25, 50, max 50)
✅ Responsive design (mobile + desktop)
✅ Clean, minimalistic design with Shadcn UI components (black/white, no purple)

### What's Excluded from Stage 1
❌ Multi-agency support
❌ User permissions and role management
❌ Agency user management (team members) - only 1 admin (Mia) in Stage 1
❌ White-labeling and custom branding
❌ Email notifications (beyond magic links and invites)
❌ Client self-service profile editing
❌ Search functionality (admin and client)
❌ Admin ability to change client subdomain (fixed after creation)
❌ Email verification (format check only)
❌ Image preview lightbox/modal (deferred to later)
❌ Linear comment syncing (comments stay in Linear only)
❌ Linear subtasks (ignored completely)
❌ Read receipts for documents/updates
❌ Unified messaging (WhatsApp, Messenger, Email)
❌ Automated testimonial collection
❌ Advanced integrations (beyond Linear)
❌ Payment processing
❌ Time tracking
❌ Custom task management (using Linear instead)
❌ Bi-directional Linear sync (Linear is source of truth)
❌ Client filtering tasks by labels (can view labels, cannot filter)

---

## 1. Project Overview

### 1.1 Vision for Stage 1
Create a professional client portal that allows a single agency to:
- Onboard clients quickly with unique portal URLs (portal.storespark.co/client-name)
- Share project updates, files, and documents with bulk upload capability (up to 10 files)
- Display invoices and contracts with PDF preview (native browser viewer)
- Sync tasks, projects, labels, and tags automatically from Linear (1:1 mapping, no comments)
- Provide clients with a centralized hub for all project information
- Track all admin actions with comprehensive activity logging (kept forever)
- Deliver a clean, minimalistic interface with intuitive left-side navigation
- Handle timezones appropriately for both clients (Luxon) and agency
- Support rich text content with images, videos, GIFs, and YouTube embeds
- Maintain 30-day recycle bin for deleted documents
- Provide single admin (Mia) full control with Google OAuth authentication

### 1.2 Target Users
**Primary User**: Agency Owner/Administrator (You)
- Full control over all client portals
- Ability to create, update, and delete content
- Manage all aspects of client information

**Secondary User**: Agency Clients
- Access unique portal URL via magic link
- View project information in a clean, modern portal
- Download invoices, contracts, and files (with preview)
- See task progress, labels, tags, and comments synced from Linear
- Navigate easily with left-side vertical navigation
- View all times in their local timezone
- Simple, read-mostly experience (no profile editing)

### 1.3 Success Criteria
- Agency owner can onboard a new client in under 5 minutes
- Clients can access their portal and find information easily
- System handles 10-20 concurrent clients smoothly
- All core features function reliably on mobile and desktop
- Linear tasks and updates sync reliably to client portals
- Clean, minimalistic UI with excellent usability

---

## 2. Technical Architecture

### 2.1 Recommended Technology Stack

**Frontend**
- **Framework**: Next.js 14+ (App Router)
- **Styling**: TailwindCSS
- **UI Components**: shadcn/ui (required)
- **Design System**: Black lines, buttons, and outlines / No purple accents
- **State Management**: React Context / Zustand
- **Forms**: React Hook Form + Zod validation
- **Animations**: Framer Motion (minimal, optional)

**Backend**
- **Runtime**: Node.js 20+
- **Database**: PostgreSQL 15+
- **ORM**: Prisma
- **API**: Next.js API Routes
- **Authentication**: NextAuth.js with Google OAuth (admin) and magic links (client)
- **Timezone Handling**: Luxon (for client and agency timezone conversion)
- **Encryption**: Application-level encryption for Linear API key using crypto library (key stored in environment variable)
- **Linear Integration**: Linear SDK / GraphQL API (1:1 project mapping, webhook for real-time sync)
- **Webhooks**: Linear webhook receiver for real-time sync (hard-coded endpoint for Stage 1)

**Infrastructure**
- **Hosting**: Vercel (Frontend + API)
- **Database**: Supabase
- **File Storage**: Vercel Blob Storage
- **CDN**: Cloudflare
- **Email**: Resend

**Development Tools**
- **Version Control**: Git + GitHub
- **Package Manager**: pnpm or npm
- **Code Quality**: ESLint + Prettier
- **Type Safety**: TypeScript

### 2.2 Database Schema (Simplified for Stage 1)

```
Tables:
├── agencies (single row for now - agency: StoreSpark)
│   ├── id
│   ├── name
│   ├── timezone (e.g., 'America/New_York')
│   ├── linear_api_key (encrypted using crypto, key in env var)
│   ├── linear_team_id
│   ├── linear_encryption_key_iv (initialization vector for encryption)
│   └── created_at
│
├── admins (plural for future scalability, but Stage 1 has only 1 admin: Mia)
│   ├── id
│   ├── agency_id (FK)
│   ├── email
│   ├── name
│   ├── google_id (for Google OAuth)
│   ├── avatar_url
│   ├── last_login_at
│   └── created_at
│
├── clients
│   ├── id
│   ├── agency_id (FK)
│   ├── email (format check only, no verification)
│   ├── full_name
│   ├── company_name
│   ├── phone
│   ├── timezone (e.g., 'America/Los_Angeles', required)
│   ├── portal_subdomain (unique, e.g., 'acme-corp', cannot be changed after creation)
│   ├── status (active, inactive, archived - never hard deleted)
│   ├── onboarded_at
│   └── created_at
│
├── client_notes (private, admin-only, no character limit)
│   ├── id
│   ├── client_id (FK)
│   ├── project_id (FK, nullable - can be assigned to project)
│   ├── admin_id (FK)
│   ├── content (text, rich text: bold, italic, lists, links)
│   ├── is_pinned (boolean)
│   ├── created_at
│   └── updated_at
│
├── projects
│   ├── id
│   ├── client_id (FK)
│   ├── linear_project_id (unique, indexed - 1:1 mapping enforced)
│   ├── title
│   ├── description
│   ├── status (not_started, in_progress, completed, archived)
│   │          Active = not_started + in_progress
│   ├── start_date
│   ├── end_date
│   ├── last_synced_at
│   └── created_at
│
├── tasks (synced from Linear, NO comments synced)
│   ├── id
│   ├── project_id (FK)
│   ├── linear_issue_id (unique, indexed)
│   ├── title
│   ├── description
│   ├── status (backlog, todo, in_progress, done, cancelled)
│   ├── due_date
│   ├── priority (low, medium, high, urgent)
│   ├── assignee_name
│   ├── labels (JSON array - from Linear, grayish color if no color)
│   ├── linear_url
│   ├── last_synced_at
│   └── created_at
│
├── updates (rich text with images, videos, GIFs, YouTube)
│   ├── id
│   ├── client_id (FK)
│   ├── project_id (FK, nullable - null = client-level update)
│   ├── title
│   ├── content (rich text: bold, italic, underline, strike, H1-H3, bullets, numbers, links, images, videos, GIFs, YouTube)
│   ├── is_published
│   ├── published_at
│   └── created_at
│
├── documents (with 30-day recycle bin)
│   ├── id
│   ├── client_id (FK)
│   ├── project_id (FK, nullable - can be client-level or project-specific)
│   ├── document_type (invoice, contract, file, other)
│   ├── title
│   ├── file_url (Vercel Blob)
│   ├── file_size (max 50 MB)
│   ├── mime_type (whitelist: PDF, JPEG, PNG, Word, Excel, ZIP, TXT, CSV, MD)
│   ├── uploaded_by (admin_id FK)
│   ├── uploaded_at
│   ├── deleted_at (nullable - soft delete, 30-day recycle bin)
│   └── hard_delete_at (nullable - auto-set to deleted_at + 30 days)
│
├── activity_log (kept forever, never deleted, includes reads and errors)
│   ├── id
│   ├── admin_id (FK)
│   ├── action (created, updated, deleted, read, failed, etc.)
│   ├── entity_type (client, project, document, etc.)
│   ├── entity_id
│   ├── description (text)
│   ├── metadata (JSON)
│   ├── created_at
│   └── Note: Logs kept forever, even if client/entity is archived
│
├── linear_sync_log (sync all issues regardless of project size)
│   ├── id
│   ├── sync_type (full, incremental, webhook)
│   ├── status (success, failed)
│   ├── records_synced
│   ├── error_message
│   └── synced_at
│
└── auth_tokens (for magic links: 1-hour login, 24-hour invite, single-use)
    ├── id
    ├── email
    ├── token
    ├── token_type (login, invite)
    ├── expires_at (1 hour for login, 24 hours for invite)
    ├── used_at (nullable - single-use enforcement)
    └── created_at
```

**Note**: `task_comments` table removed - Linear comments are NOT synced to portal (comments stay in Linear only).

### 2.3 Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│              CLIENT BROWSER                             │
│       (Mobile Responsive / Desktop)                     │
│       Left-side Vertical Navigation                     │
│   Unique URL: portal.storespark.co/client-name          │
│   Admin URL: portal.storespark.co/admin                 │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│        NEXT.JS APPLICATION (Vercel)                     │
│                                                         │
│  ┌──────────────────┐  ┌──────────────────────────┐   │
│  │   Client Portal  │  │     Admin Panel          │   │
│  │   (Shadcn UI)    │  │   (Left Nav, Shadcn)     │   │
│  │   Magic Links    │  │   Google OAuth           │   │
│  │   (1hr login,    │  │   (Single admin: Mia)    │   │
│  │    24hr invite,  │  │                          │   │
│  │    single-use)   │  │                          │   │
│  │   Client TZ      │  │   Agency TZ (Luxon)      │   │
│  └──────────────────┘  └──────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │   API Routes + Linear Webhook (hard-coded)      │   │
│  │   Encryption: crypto lib (key in env var)       │   │
│  └─────────────────────────────────────────────────┘   │
└──┬──────────────────────┬───────────────────────────────┘
   │                      │
   ▼                      ▼
┌──────────────────┐  ┌──────────────────────────────┐
│    DATABASE      │  │      LINEAR API              │
│   PostgreSQL     │  │   1:1 Project Mapping        │
│   Supabase       │  │   Tasks, Labels, Tags        │
│   (Luxon TZ)     │  │   NO Comments Synced         │
│                  │  │   Webhooks (hard-coded)      │
│                  │  │   Ignore Subtasks            │
└──────────────────┘  └──────────────────────────────┘
   │
   ▼
┌──────────────────────────────────────────────────────┐
│          VERCEL BLOB STORAGE                         │
│   Documents & Files (30-day recycle bin)             │
│   Max 50 MB, Whitelist: PDF, JPEG, PNG, Word,        │
│   Excel, ZIP, TXT, CSV, MD                           │
│   Images for updates (compressed/optimized)          │
└──────────────────────────────────────────────────────┘
```

---

## 3. Core Features Breakdown

### 3.1 Authentication System

**Agency Admin Authentication**
- **Google OAuth** (Sign in with Google)
- Only 1 admin in Stage 1: Mia (future: multiple admins)
- Session management with NextAuth.js
- Automatic profile creation on first login
- Store Google ID, email, name, avatar from Google
- Secure admin routes with middleware
- **Sliding session expiry** (30-day, extends on activity)
- **No session expiry warnings** to user
- **Sessions never expire during user activity**
- Admin panel URL: `portal.storespark.co/admin`

**Client Authentication**
- **Magic link authentication** (no password required)
- **Login link duration: 1 hour** (Supabase max for login)
- **Invite link duration: 24 hours** (Supabase max for invite)
- **Single-use links** (token marked as used after first click)
- **Expired link behavior**: Redirect to login screen with "Link expired" message
- Clients can request new magic links each time they want to login
- One-click portal access via unique URL + magic link email
- Each client has unique path-based URL (e.g., `portal.storespark.co/acme-corp`)
- **Sliding session expiry** (7-day, extends on activity)
- **No session expiry warnings** to user
- **Sessions never expire during user activity**
- Logout functionality

**Technical Requirements**
- Implement NextAuth.js with Google Provider (admin)
- Implement magic link system with Supabase (client)
- JWT token management
- Protected API routes
- Middleware for route protection
- Row-level security (clients only see their data)
- Token tracking in `auth_tokens` table (token_type, expires_at, used_at)
- Session management: Extend expiry on every authenticated request (sliding window)

---

### 3.2 Agency Admin Panel

**Layout**: Left-side vertical navigation (consistent with client portal)

**Navigation Menu**:
- Dashboard
- Clients
- Projects
- Documents
- Updates
- Linear Integration
- Activity Log
- Settings

#### 3.2.1 Dashboard Overview
**Purpose**: Central hub for agency owner (Mia) to manage all clients and content

**Features**:
- Overview statistics (total clients, active projects, pending tasks)
- Recent activity feed (from activity_log table, kept forever)
- Quick actions (add client, create update, upload document, bulk upload)
- **No search functionality in Stage 1** (deferred to Stage 2)
- Timezone display (agency timezone for all dates/times using Luxon)

**UI Components**:
- Stats cards with key metrics
- Activity timeline (with filters)
- Quick action buttons
- Client list with filters
- Empty states when no data

#### 3.2.2 Client Management
**Features**:
- Create new client profile with unique portal URL (path-based)
- Edit client information (only admin can edit, not clients)
- View client list with filters (no search in Stage 1)
- Archive clients (never hard deleted, kept forever for GDPR)
- View individual client dashboard preview
- View/add private client notes (no character limit)
- Track client activity (activity log kept forever)

**Form Fields**:
- Full name (required)
- Email (required, unique, **format check only - no verification**)
- Company name
- Phone number
- Timezone (dropdown, required - suggested based on IP or manual selection)
- Portal subdomain (auto-generated from company name, editable on creation, **cannot be changed after creation**)
- Profile photo (optional)

**Email Handling**:
- Format check only (valid email structure)
- No email verification in Stage 1
- **If email bounces**: Notify admin, allow changing client's email

**Client Notes Section**:
- Private notes visible only to admin
- Can be client-level or assigned to specific project
- Add/edit/delete notes
- Pin important notes to top
- Timestamp and admin name on each note
- **Rich text support**: Bold, italic, lists, links (simpler than main editor)
- **No character limit**

**Actions**:
- Generate unique portal URL (`portal.storespark.co/client-subdomain`)
- Send portal access link (24-hour invite magic link via email)
- Copy portal URL to clipboard
- Resend access email
- View portal as client (preview mode)
- Archive client (with confirmation dialog)
- Export client data

#### 3.2.3 Project Management
**Features**:
- Create projects for clients (typically 1, but can be multiple)
- Edit project details
- Set project status (not_started, in_progress, completed, archived)
- Associate multiple projects per client
- Set start and end dates
- Auto-archive when Linear project is archived
- Delete project (with confirmation dialog showing impact)

**Project Status Definitions**:
- **not_started**: Project created but not yet begun
- **in_progress**: Project actively being worked on
- **completed**: Project successfully finished, all tasks done, approved by client
- **archived**: Project won't be completed, deprecated, essentially deleted but hidden
- **Active** (composite): not_started + in_progress (shown to clients)
- **Clients see**: Active + Completed projects only (NOT archived)

**Project Deletion Behavior**:
- Confirmation dialog shows impact (documents will be untied, tasks remain)
- Associated documents untied from project but remain at client level
- Documents still visible and accessible to client
- Tasks remain linked to project
- Soft delete with 30-day recycle bin option (future)

**Project Details**:
- Project title
- Description (rich text)
- Status indicator (badge with color)
- Timeline (start/end dates, displayed in agency timezone)
- Associated tasks count (from Linear)
- Associated documents count
- Associated updates count
- Last sync timestamp (Linear, displayed in agency timezone)

#### 3.2.4 Linear Integration & Project Mapping
**Features**:
- Connect Linear account (API key configuration in Settings, encrypted)
- Map Linear projects to clients (**strict 1:1 - 1 Linear project → 1 Client only**)
- Automatic task sync from Linear issues
- Sync labels and tags from Linear (NO comment syncing)
- Webhook receiver for real-time updates (hard-coded endpoint in Stage 1)
- Manual sync trigger
- View sync status and history
- Handle archived Linear projects (auto-archive in portal)
- **Sync all Linear issues regardless of project size** (handle pagination and rate limits)

**Linear API Key Encryption**:
- Application-level encryption using Node.js crypto library
- Encryption key stored in environment variable
- Initialization vector (IV) stored in database
- Encrypted API key stored in agencies.linear_api_key

**Linear Project Mapping**:
- Select Linear team
- View available Linear projects (**unmapped projects only** - prevent double-mapping)
- Map Linear project → Client/Project in portal (1:1 mapping strictly enforced)
- Set sync preferences (which statuses to show clients)
- Configure task visibility rules
- Prevent re-mapping of already-mapped Linear projects (UI shows only unmapped)

**Sync Behavior**:
- Auto-sync Linear issues → Portal tasks
- Sync labels/tags as JSON array
- **NO comment syncing** (Linear comments stay in Linear, portal comments stay in portal - completely separate)
- Respect Linear status workflow (backlog, todo, in_progress, done, cancelled)
- Sync task priority, assignee, due date
- **Labels without colors**: Use grayish default color (#9ca3af or similar)
- **Clients can view labels**: Display as badges in task list
- **Clients cannot filter by labels** in Stage 1 (filtering deferred to Stage 2)
- **No limit on number of labels per task**
- **No subtasks support** (Linear subtasks completely ignored)
- One-way sync (Linear is source of truth)
- Webhook for real-time updates (hard-coded endpoint for Stage 1)
- Fallback polling (every 15 minutes) in case webhook fails
- **When Linear project archived** → Auto-archive portal project
- **Sync all issues** regardless of project size (paginate API calls, handle rate limits)

#### 3.2.5 Updates/News Feed
**Features**:
- Create **project-level** updates (associated with specific project)
- Create **client-level** updates (visible to client, not project-specific)
- Draft and publish updates
- Schedule updates (future publish date)
- Edit/delete updates (with confirmation dialog)
- View update history
- Filter by project or client-level

**Update Components**:
- **Rich text editor** (TipTap recommended) with **medium+ formatting**:
  - **Text formatting**: Bold, italic, underline, strikethrough
  - **Headings**: H1, H2, H3
  - **Lists**: Bullet lists and numbered lists
  - **Links**: Hyperlinks
  - **Images**: Upload and embed images (stored in Vercel Blob, compressed/optimized, 50 MB limit)
  - **Videos**: Embed videos (stored in Vercel Blob, compressed/optimized, 50 MB limit)
  - **GIFs**: Upload and embed GIFs
  - **YouTube embeds**: Embed YouTube videos via URL
  - **Copy from Word**: Preserve styles when copying from Word docs (headings, paragraphs, lists, formatting)
  - **No code blocks or tables** in Stage 1 (deferred to Stage 2)
  - Images/videos in updates count towards bulk upload 10-file limit (though unlikely to upload 10 at once)
- Publish/draft toggle
- Publish date selector
- Project association (optional - if null, it's client-level update)
- Preview mode
- Empty state when no updates

#### 3.2.6 Document Management
**Features**:
- Upload documents (invoices, contracts, files)
- **Bulk upload** (up to 10 files at once)
- Organize by document type
- Associate documents with clients and/or projects
- **Documents can be client-level** (no project association)
- **Documents can be project-specific** (associated with project)
- Preview documents (**PDF only using native browser viewer**, no image lightbox in Stage 1)
- Download documents (signed URLs, 1-hour expiry)
- Delete documents (30-day recycle bin, then hard delete)
- Track who uploaded (admin name)
- **Filename conflict handling**: Ask admin to keep both or replace

**Document Types**:
- Invoice
- Contract
- Proposal
- Asset/File
- Other

**Supported File Types** (whitelist):
- **Documents**: PDF, DOC, DOCX, XLS, XLSX
- **Images**: JPEG, PNG
- **Archives**: ZIP
- **Text**: TXT, CSV, MD (Markdown)
- **Validation**: MIME type check + file extension validation
- **Any file over 50 MB**: Prevent upload, show clear error message BEFORE upload attempt

**Upload System**:
- Drag-and-drop interface
- **Bulk/multiple file upload** (up to 10 files at once)
- **If user tries to upload >10 files**: Show error message in frontend, reject ALL files (don't accept any)
- **If some files fail during bulk upload**: Upload successful ones, show error message listing failed files
- **Mixed document types allowed** in bulk upload
- File type validation (whitelist above)
- Size limits (50 MB max per file, checked before upload)
- Progress indicators for each file
- Upload to Vercel Blob Storage (compressed and optimized)
- **Filename conflict detection** (per client, case-insensitive):
  - When duplicate filename detected → Show dialog for EACH duplicate
  - Options: "Keep both" (add `(2)`, `(3)`, etc. in brackets) or "Replace existing"
  - Client cannot have two files with same name (case-insensitive check)
- Empty state when no documents

**Document Deletion Flow**:
- Click delete → Confirmation dialog appears
- Confirmation shows: "File will be moved to recycle bin for 30 days"
- On confirm: Document soft-deleted (`deleted_at` set, `hard_delete_at` = deleted_at + 30 days)
- Recycle bin view (optional): Show deleted documents, allow restore within 30 days
- After 30 days: Automated job hard-deletes file from Vercel Blob and database
- **If admin deletes project**: Associated documents untied but remain at client level (not deleted)

#### 3.2.7 Activity Log
**Purpose**: Audit trail of all admin actions for accountability and troubleshooting

**Features**:
- Automatically log all significant admin actions
- **Logs kept forever** (never deleted, even if client/entity is archived)
- View activity log with filters
- Search by action type, entity, or admin
- Pagination (selectable: 10, 25, 50 per page, max 50)
- Export activity log (CSV)

**Logged Actions**:
- Client created/updated/archived
- Project created/updated/archived/deleted
- Document uploaded/deleted
- Update published/deleted
- Linear project mapped/unmapped
- Linear sync triggered (success/failure)
- Client notes added/updated/deleted
- Settings changed
- **Read operations** (e.g., admin viewed client profile)
- **Failed operations/errors** (e.g., upload failed, sync error)

**Log Entry Details**:
- Timestamp (agency timezone using Luxon)
- Admin name and avatar
- Action type (created, updated, deleted, read, failed, etc.)
- Entity type (client, project, document, etc.)
- Entity name/ID
- Description (human-readable)
- Metadata (JSON with details, error messages for failures)

**Retention Policy**:
- **Keep all logs forever**
- Never delete logs, even when:
  - Client is archived
  - Project is deleted
  - Document is hard-deleted after 30 days
  - Admin account is removed (future)
- Only exception: GDPR anonymization requests (replace personal data with "Anonymized User")

**UI Features**:
- Filter by date range
- Filter by action type
- Filter by entity type
- Filter by admin (future: multiple admins)
- Real-time updates (new actions appear)
- Empty state when no activity

---

### 3.3 Client Portal (Client-Facing)

#### 3.3.1 Client Dashboard
**Purpose**: Central hub where clients view all their information

**Navigation Structure**:
- **Left-side vertical navigation bar** (fixed position)
  - Dashboard (home icon)
  - Projects
  - Tasks (synced from Linear)
  - Documents
  - Updates
- Clean, minimalistic design using shadcn/ui components
- Black outlines, borders, and buttons
- Neutral color palette (no purple accents)
- Subtle hover states and transitions

**Main Content Area - Layout Sections**:
1. **Welcome Header**
   - Client name (large, clear typography)
   - Quick stats (projects active, tasks pending, documents available)
   - **All timestamps in client's timezone**

2. **Active Projects Widget**
   - Card-based layout showing **all active projects**
   - Project name and status badge
   - Progress bars (based on Linear task completion)
   - Click to view project details
   - Empty state if no projects

3. **Recent Updates Feed**
   - Chronological list of **both project-level and client-level** updates
   - Read/unread indicators (subtle dot)
   - Expandable update cards
   - Date stamps (client timezone)
   - Pagination (selectable: 10, 25, 50 per page)

4. **Tasks Overview** (Synced from Linear)
   - Grouped by status (todo, in_progress, ready_for_review, blocked, done)
   - Task title and project association
   - Due date highlighting (red for overdue, client timezone using Luxon)
   - Assignee name
   - **Labels/tags displayed as badges** (from Linear, grayish if no color)
   - **No label filtering** in Stage 1 (clients can view labels but not filter by them)
   - Link to Linear (optional, for context)
   - **NO comment count** (comments not synced from Linear)
   - Empty state if no tasks

5. **Documents Section**
   - Recent documents grid/list
   - **Shows all client documents** (both client-level and project-specific)
   - Filter by type (invoices, contracts, files, all)
   - Filter by project
   - Download buttons with icons
   - **Preview capability: PDF only** (native browser viewer, no image preview in Stage 1)
   - Upload date (client timezone using Luxon)
   - Empty state if no documents

#### 3.3.2 Project Detail View
**Features**:
- Project title and description
- Status badge (not_started, in_progress, completed - never show archived to clients)
- Timeline visualization (start/end dates, client timezone using Luxon)
- Associated tasks list (from Linear)
- Project-specific updates
- Project-specific documents
- **NO task comments** (comments not synced from Linear)

**Components**:
- Project header with status badge
- Task list with status indicators, labels/tags as badges
- **NO comments count** (not synced)
- Updates feed (filtered to project + client-level updates)
- Document library (filtered to project only)
- All dates in client timezone using Luxon
- Pagination for tasks (selectable: 10, 25, 50)
- Empty states for tasks, updates, documents

#### 3.3.3 Documents Library
**Features**:
- Grid/list view toggle
- **Filter by document type** (invoice, contract, proposal, file, all)
- **Filter by project** (all projects, specific project, client-level only)
- **No search functionality** in Stage 1 (deferred to Stage 2)
- Sort by date (newest first) or name (A-Z)
- Download buttons (signed URLs, 1-hour expiry)
- **PDF preview only** (native browser viewer, **no image lightbox/modal in Stage 1**)
- Pagination (selectable: 10, 25, 50 per page, max 50)
- Upload date in client timezone using Luxon
- Empty state when no documents

**Document Card**:
- Document icon (based on type and mime type)
- Document title
- Upload date (client timezone using Luxon)
- File size (KB/MB)
- Project badge (if associated with project)
- Download button
- Preview button (PDF only, not images/Word/Excel)

#### 3.3.4 Updates/News Feed
**Features**:
- Chronological list of **all updates** (project-level + client-level)
- Read more/collapse functionality
- **Filter by project** (all, specific project, client-level only)
- Rich text rendering (bold, italic, lists, headings, links, images)
- Date stamps (client timezone)
- Pagination (selectable: 10, 25, 50 per page)
- Project badge on project-specific updates
- Empty state when no updates

---

### 3.4 File Upload & Storage System

**Requirements**:
- Secure file upload to **Vercel Blob Storage**
- Signed URLs for secure downloads (1-hour expiry)
- File type validation (whitelist only)
- Virus scanning (optional, recommend ClamAV for future)
- Automatic thumbnail generation for images (future)
- **Preview support for PDF and images only**

**Supported File Types**:
- Documents: PDF, DOC, DOCX, XLS, XLSX
- Images: JPG, PNG, GIF, SVG
- Archives: ZIP
- Other: TXT, CSV

**Preview Capability**:
- **PDF**: In-browser preview using browser's PDF viewer
- **Images (JPG, PNG, GIF, SVG)**: In-browser preview with zoom
- **Other files**: Download only (no preview)

**Storage Structure**:
```
agency-{id}/
  └── clients/
      └── {client-id}/
          ├── invoices/
          ├── contracts/
          └── files/
```

**Vercel Blob Benefits**:
- 10GB free tier
- $0.15/GB beyond free tier
- Automatic CDN distribution
- Simple 3-line upload code
- Signed URLs built-in

---

### 3.5 Design System & UI Specifications

**Core Design Principles**:
- **Minimalism**: Clean, uncluttered interfaces with generous white space
- **Clarity**: Clear typography hierarchy and visual organization
- **Consistency**: Consistent patterns across all screens
- **Accessibility**: WCAG 2.1 AA compliant

**Visual Design Guidelines**:
- **Primary UI Elements**: Black (#000000) or near-black (#18181b)
- **Borders & Outlines**: Black or dark gray (1px solid)
- **Buttons**:
  - Primary: Black background with white text
  - Secondary: White background with black border and black text
  - Hover: Subtle opacity change or background shift
- **Typography**:
  - Sans-serif font family (Inter or similar)
  - Clear hierarchy (48px/36px/24px/16px/14px)
  - Line height: 1.5 for body text
- **Color Palette**:
  - Background: White (#ffffff) / Light gray (#fafafa)
  - Text: Black (#000000) / Gray (#71717a)
  - Success: Green (#22c55e)
  - Error: Red (#ef4444)
  - Warning: Orange (#f97316)
  - **No purple or violet colors**
- **Spacing System**:
  - Base unit: 4px
  - Scale: 4, 8, 12, 16, 24, 32, 48, 64px
- **Border Radius**:
  - Buttons: 6px
  - Cards: 8px
  - Modals: 12px

**Shadcn/ui Components to Use**:
- Button, Card, Input, Label, Textarea
- Select, Dialog, Sheet, Tabs, Table
- Dropdown Menu, Avatar, Badge, Separator
- Alert, Toast (for notifications)
- Command (for search - future)
- Progress, Skeleton (for loading states)
- Alert Dialog (for confirmations)

**Icons**:
- Lucide Icons (consistent icon library)
- 20px or 24px size for UI icons
- Black color with hover states

---

### 3.6 UX Patterns

#### 3.6.1 Confirmation Dialogs
**When to Show**:
- Before deleting client
- Before deleting project
- Before deleting document
- Before deleting update
- Before archiving client/project
- When duplicate filename detected (keep both / replace)

**Dialog Structure**:
- Clear title (e.g., "Delete Client?")
- Description with consequences
- Cancel button (secondary)
- Confirm button (primary, red for destructive actions)
- Escape key to cancel

#### 3.6.2 Empty States
**Where to Show**:
- No clients yet
- No projects yet
- No documents yet
- No updates yet
- No tasks yet
- No activity log entries
- No client notes

**Empty State Components**:
- Relevant icon (subtle, large)
- Clear heading ("No documents yet")
- Helpful description
- Call-to-action button (e.g., "Upload first document")
- Illustration or icon (minimal, on-brand)

#### 3.6.3 Custom Error Pages
**404 Page (Not Found)**:
- Clear "Page not found" message
- Simple illustration or icon
- Link back to dashboard
- Search box (optional)
- Clean, minimal design matching portal

**500 Page (Server Error)**:
- "Something went wrong" message
- Apologetic tone
- "Try again" button
- Link back to dashboard
- Contact support link
- Error ID for support reference

---

### 3.7 Timezone Handling

**Client Portal**:
- All timestamps displayed in **client's timezone**
- Timezone stored in `clients.timezone` field (required on creation)
- Format: "America/Los_Angeles", "Europe/London", etc. (IANA timezone database)
- Detect timezone on client creation (suggest based on IP or ask admin to select manually)
- Convert from UTC on display using Luxon

**Admin Panel**:
- All timestamps displayed in **agency's timezone** (StoreSpark's timezone)
- Timezone stored in `agencies.timezone` field
- Admin sees all dates/times in their timezone
- Activity log uses agency timezone

**Technical Implementation**:
- **Use Luxon** for all timezone conversions (not date-fns-tz)
- Store all dates/times as UTC in database (PostgreSQL TIMESTAMP WITH TIME ZONE)
- Display format: "Jan 10, 2025 at 2:30 PM PST"
- Relative times: "2 hours ago" (using client/agency timezone as reference)
- Timezone dropdown: Use IANA timezone database names
- Handle edge cases: DST transitions, timezone changes

---

### 3.8 Pagination System

**Selectable Page Size**:
- Options: 10, 25, 50 per page
- Max limit: 50 (to prevent performance issues)
- Default: 25 per page
- Save preference in localStorage

**Where Applied**:
- Documents list
- Tasks list
- Updates feed
- Activity log
- Client notes
- Any list with >25 items

**UI Components**:
- Page size selector (dropdown)
- Page number display ("Showing 1-25 of 142")
- Previous/Next buttons
- First/Last page buttons
- Current page indicator

---

### 3.9 Responsive Design Requirements

**Mobile Breakpoints**:
- Mobile: 320px - 767px
- Tablet: 768px - 1023px
- Desktop: 1024px+

**Mobile-First Features**:
- Collapsible left sidebar (hamburger toggle on mobile)
- Touch-optimized buttons (44px min)
- Swipe gestures for cards
- Collapsible sections
- Bottom sheet for quick actions
- Responsive vertical navigation (collapses to icon-only on tablet)

**Performance Targets**:
- First Contentful Paint: <1.5s
- Largest Contentful Paint: <2.5s
- Time to Interactive: <3.5s
- Lighthouse Score: 90+

---

## 4. User Flows

### 4.1 Agency Owner Flow

```
1. Admin Login (Google OAuth)
   └─> Click "Sign in with Google"
       └─> Authorize with Google account
           └─> Redirect to Admin Dashboard
               └─> Session created (30-day expiry)

2. Create New Client
   └─> Click "Add Client"
       └─> Fill client form (name, email, company, phone, timezone)
           └─> Portal subdomain auto-generated (e.g., "acme-corp")
               └─> Submit
                   └─> Client created (never hard deleted, can only be archived)
                       └─> Unique portal URL generated (portal.storespark.co/acme-corp)
                           └─> Send 24-hour invite magic link email to client
                               └─> Activity log entry created (kept forever)

3. Add Private Client Note
   └─> Navigate to client detail page
       └─> Scroll to Notes section
           └─> Click "Add Note"
               └─> Write note (rich text)
                   └─> Optionally pin note
                       └─> Save
                           └─> Activity log entry created

4. Upload Invoice (Single File)
   └─> Select client
       └─> Navigate to Documents
           └─> Click "Upload"
               └─> Select file type (Invoice)
                   └─> Select project (or leave client-level)
                       └─> Drag-and-drop file or browse
                           └─> System checks for duplicate filename
                               └─> If duplicate: Show dialog (keep both / replace)
                                   └─> Upload file to Vercel Blob
                                       └─> File appears in client portal
                                           └─> Activity log entry created

5. Bulk Upload Documents
   └─> Select client
       └─> Navigate to Documents
           └─> Click "Bulk Upload"
               └─> Select file type (for all files)
                   └─> Select project (optional)
                       └─> Drag-and-drop up to 10 files
                           └─> Each file shows progress bar
                               └─> System checks each for duplicates
                                   └─> Handle conflicts per file
                                       └─> All files upload to Vercel Blob
                                           └─> Files appear in client portal
                                               └─> Activity log entries created

6. Create Project Update (Client-level)
   └─> Navigate to Updates
       └─> Click "New Update"
           └─> Fill title
               └─> Write update in rich text editor (bold, lists, headings, links, images)
                   └─> Upload images (optional)
                       └─> Leave project field empty (client-level update)
                           └─> Publish
                               └─> Appears in client feed (visible to all client projects)
                                   └─> Activity log entry created

7. Create Project Update (Project-specific)
   └─> Select project
       └─> Click "New Update"
           └─> Fill title
               └─> Write update (rich text + images)
                   └─> Select specific project
                       └─> Publish
                           └─> Appears in client feed (tagged with project)
                               └─> Activity log entry created

8. Setup Linear Integration
   └─> Navigate to Settings → Linear Integration
       └─> Enter Linear API key
           └─> Select Linear team
               └─> Save configuration
                   └─> System validates API key
                       └─> Activity log entry created

9. Map Linear Project to Client (1:1 Mapping)
   └─> Navigate to Linear Integration
       └─> Click "Map Project"
           └─> Select client
               └─> View available Linear projects (unmapped only)
                   └─> Select Linear project
                       └─> Confirm mapping (strict 1:1 enforced)
                           └─> Create portal project linked to Linear
                               └─> Trigger initial sync
                                   └─> Tasks, labels, tags sync (NO comments)
                                       └─> Sync log entry created
                                           └─> Activity log entry created

10. Trigger Manual Linear Sync
    └─> Navigate to Linear Integration
        └─> Click "Sync Now"
            └─> System fetches latest Linear data
                └─> Updates tasks, labels, tags (NO comments)
                    └─> Archives portal project if Linear project archived
                        └─> Sync log entry created
                            └─> Activity log entry created

11. View Activity Log
    └─> Navigate to Activity Log
        └─> Filter by date range, action type, or entity
            └─> Select page size (10, 25, 50)
                └─> View detailed activity history
                    └─> Export to CSV (optional)
```

### 4.2 Client Flow

```
1. Client Access Portal (First Time)
   └─> Receive welcome email with 24-hour invite magic link
       └─> Email contains unique portal URL (portal.storespark.co/acme-corp)
           └─> Click magic link
               └─> Token validated (single-use)
                   └─> Session created (7-day sliding expiry)
                       └─> Redirect to Client Dashboard
                           └─> See welcome message with name
                               └─> All dates/times in client's timezone (using Luxon)

2. Client Access Portal (Returning)
   └─> Navigate to unique portal URL (portal.storespark.co/acme-corp)
       └─> If session active: Logged in automatically
           └─> If session expired: Click "Send Magic Link"
               └─> Receive email (1-hour magic link)
                   └─> Click link
                       └─> Authenticated

3. Navigate Client Portal
   └─> Use left-side vertical navigation
       └─> Dashboard (home icon)
       └─> Projects
       └─> Tasks (from Linear)
       └─> Documents
       └─> Updates

4. View Project Updates (Both Project + Client-level)
   └─> Dashboard shows recent updates (mixed project and client-level)
       └─> Updates tagged with project badge if project-specific
           └─> Click "View All Updates"
               └─> Filter by project or "All"
                   └─> Select page size (10, 25, 50)
                       └─> See chronological feed
                           └─> Expand update to read (rich text + images)
                               └─> All dates in client timezone

5. Download Invoice with Preview
   └─> Navigate to Documents
       └─> Filter by "Invoices"
           └─> Filter by project (or "All")
               └─> Click invoice card
                   └─> Preview PDF in browser
                       └─> Click download button
                           └─> Signed URL generated
                               └─> File downloads

6. Check Task Progress (Synced from Linear)
   └─> Dashboard shows tasks overview
       └─> Tasks grouped by status
           └─> See labels/tags as badges (from Linear)
               └─> **NO comment count** (comments not synced)
                   └─> Click task to see details
                       └─> View task description
                           └─> See due date (client timezone using Luxon)
                               └─> See assignee name
                                   └─> Navigate to specific project
                                       └─> View detailed task list (paginated 10, 25, 50)
                                           └─> Filter tasks by status

7. View All Client Documents (Client-level + Project-specific)
   └─> Navigate to Documents
       └─> See all documents (both client-level and project-specific)
           └─> Filter by type (invoice, contract, file, all)
               └─> Filter by project (all, specific project, client-level only)
                   └─> Select page size (10, 25, 50)
                       └─> Sort by date or name
                           └─> Preview PDF only (native browser viewer, no image preview in Stage 1)
                               └─> Download files (signed URLs, 1-hour expiry)
```

---

## 5. Development Phases

### Phase 1: Foundation & Setup (Week 1-2)
**Deliverables**:
- [ ] Project repository setup (Next.js, TypeScript, TailwindCSS)
- [ ] Database setup (PostgreSQL + Prisma)
  - [ ] Complete schema with all tables (agencies, admins, clients, client_notes, projects, tasks, task_comments, updates, documents, activity_log, linear_sync_log, auth_tokens)
  - [ ] Timezone fields in agencies and clients tables
  - [ ] Portal subdomain field in clients table
- [ ] Authentication system (NextAuth.js)
  - [ ] **Google OAuth for admin** (Sign in with Google)
  - [ ] Magic link system for clients
  - [ ] Session management (30-day admin, 7-day client)
- [ ] Basic routing structure
- [ ] UI component library setup (shadcn/ui)
  - [ ] Black/white color scheme (no purple)
  - [ ] Component customization
- [ ] Admin login page (Google OAuth button)
- [ ] Agency dashboard skeleton with left-side navigation
- [ ] Timezone utility functions (date-fns-tz or luxon)

**Estimated Hours**: 50-70 hours

---

### Phase 2: Admin Panel - Core Features (Week 3-4)
**Deliverables**:
- [ ] Client management CRUD
  - [ ] Create client form (with timezone selection, portal subdomain generation)
  - [ ] Client list view (with pagination, filters)
  - [ ] Edit client form (admin only can edit)
  - [ ] Archive client (with confirmation dialog)
  - [ ] Unique portal URL generation (portal.agency.com/subdomain)
- [ ] **Client notes system** (NEW)
  - [ ] Add/edit/delete private notes
  - [ ] Pin important notes
  - [ ] Rich text support for notes
  - [ ] Display admin name and timestamp (agency timezone)
- [ ] Project management CRUD
  - [ ] Create project form
  - [ ] Project list view (with pagination)
  - [ ] Edit project form
  - [ ] Delete project (with confirmation dialog)
  - [ ] Archive project
- [ ] **Activity log system** (NEW)
  - [ ] Automatic logging of all admin actions
  - [ ] Activity log view with filters (date, action type, entity type, admin)
  - [ ] Pagination (selectable: 10, 25, 50)
  - [ ] Display in agency timezone
  - [ ] CSV export
- [ ] Basic admin dashboard with stats
  - [ ] Overview statistics
  - [ ] Recent activity feed
  - [ ] Quick actions
  - [ ] Timezone display (agency timezone)
- [ ] **Confirmation dialogs** (NEW)
  - [ ] Delete/archive confirmations
  - [ ] Destructive action warnings
  - [ ] Alert Dialog component (shadcn)
- [ ] **Empty states** (NEW)
  - [ ] No clients, projects, documents, updates, notes, activity
  - [ ] Helpful descriptions and CTAs
  - [ ] Icons and illustrations

**Estimated Hours**: 80-100 hours

---

### Phase 3: Linear Integration & Content Management (Week 5-6)
**Deliverables**:
- [ ] Linear integration setup
  - [ ] Linear SDK integration
  - [ ] API key configuration UI (in Settings)
  - [ ] **Encrypted Linear API key storage** (crypto library, env var)
  - [ ] Team and project fetching
  - [ ] **Project mapping interface (1 Linear project → 1 Client, strict 1:1 enforcement)**
  - [ ] **Show only unmapped Linear projects**
  - [ ] Webhook receiver endpoint (with signature verification)
  - [ ] **Sync service** (issues → tasks, labels, tags ONLY - NO comments)
  - [ ] **Sync labels/tags as JSON array**
  - [ ] **Grayish default color for labels without colors**
  - [ ] **Ignore Linear subtasks**
  - [ ] **Handle archived Linear projects** (auto-archive portal project)
  - [ ] Sync status dashboard with logs
  - [ ] Manual sync trigger
  - [ ] Sync error handling and retry logic
- [ ] Updates/News feed system
  - [ ] Rich text editor integration (TipTap)
    - [ ] Bold, italic, underline, lists, headings, links
    - [ ] **Image upload support**
    - [ ] Medium formatting (no code blocks/tables)
  - [ ] Create/edit/delete updates (with confirmation dialogs)
  - [ ] Publish/draft functionality
  - [ ] **Project-level OR client-level updates** (project_id nullable)
  - [ ] Updates list with filters and pagination
- [ ] Document upload system
  - [ ] File upload interface (drag-and-drop)
  - [ ] **Bulk upload** (up to 10 files at once)
  - [ ] **Duplicate filename detection and handling** (dialog: keep both / replace)
  - [ ] **Vercel Blob Storage integration**
  - [ ] Document type categorization
  - [ ] **Client-level OR project-specific** documents
  - [ ] Document list view with filters and pagination
  - [ ] **PDF and image preview** (in-browser)
  - [ ] Signed URLs for downloads (1-hour expiry)
  - [ ] Progress indicators for uploads

**Estimated Hours**: 90-120 hours

---

### Phase 4: Client Portal - Frontend (Week 7-8)
**Deliverables**:
- [ ] Client authentication (magic links)
  - [ ] Unique portal URL routing (portal.agency.com/subdomain)
  - [ ] Magic link token validation
  - [ ] Session management (7-day expiry)
- [ ] Left-side vertical navigation
  - [ ] Navigation component (Shadcn Sheet/Sidebar)
  - [ ] Collapsible on mobile (hamburger menu)
  - [ ] Icon-only mode on tablet
  - [ ] Navigation menu items (Dashboard, Projects, Tasks, Documents, Updates)
  - [ ] Active state indicators
- [ ] Client dashboard layout
  - [ ] Welcome header with client name
  - [ ] Quick stats cards
  - [ ] **All timestamps in client's timezone**
  - [ ] Active projects widget (cards showing all active projects)
  - [ ] Recent updates feed (project + client-level mixed)
  - [ ] Tasks overview (synced from Linear with labels/tags badges)
  - [ ] Documents section (grid view)
  - [ ] Empty states for all sections
- [ ] Project detail view
  - [ ] Project info and status badge
  - [ ] Timeline visualization (start/end dates in client timezone)
  - [ ] Linear tasks list (filtered by project, with pagination)
  - [ ] **Task labels/tags displayed as badges**
  - [ ] **NO task comments** (comments not synced from Linear)
  - [ ] Project-specific updates feed
  - [ ] Project-specific documents library
  - [ ] All dates in client timezone
  - [ ] Empty states
- [ ] Documents library
  - [ ] Grid/list view toggle
  - [ ] **Filter by type** (invoice, contract, file, all)
  - [ ] **Filter by project** (all, specific project, client-level only)
  - [ ] Sort by date or name
  - [ ] **PDF and image preview modal**
  - [ ] Download with signed URLs
  - [ ] **Pagination** (selectable: 10, 25, 50)
  - [ ] Upload date in client timezone
  - [ ] Empty state
- [ ] Tasks page
  - [ ] All Linear tasks list
  - [ ] **Labels/tags as badges**
  - [ ] **NO comment count** (comments not synced)
  - [ ] Task detail view (description, labels, tags, due date - NO comments)
  - [ ] Filter by status, project
  - [ ] Pagination
  - [ ] Due dates in client timezone
  - [ ] Empty state
- [ ] Updates feed view
  - [ ] Chronological list (project + client-level)
  - [ ] **Project badge on project-specific updates**
  - [ ] Filter by project (all, specific, client-level only)
  - [ ] Rich text rendering (bold, lists, headings, links, images)
  - [ ] Read more/collapse functionality
  - [ ] Pagination
  - [ ] Dates in client timezone
  - [ ] Empty state
- [ ] Design system implementation
  - [ ] Black/white color scheme (no purple)
  - [ ] Shadcn components with custom styling
  - [ ] Consistent spacing and typography
  - [ ] Lucide icons
- [ ] **Custom error pages** (NEW)
  - [ ] 404 page (clean, with back link)
  - [ ] 500 page (with error ID and support link)

**Estimated Hours**: 80-100 hours

---

### Phase 5: UI Polish & Refinements (Week 9-10)
**Deliverables**:
- [ ] Linear integration refinements
  - [ ] Error handling for sync failures
  - [ ] Retry logic for webhooks
  - [ ] Sync conflict resolution
  - [ ] Performance optimization for large task lists
  - [ ] **Labels/tags display optimization**
  - [ ] **Handle labels without colors** (grayish default)
- [ ] Mobile responsive design refinements
  - [ ] Vertical navigation mobile behavior (collapsible)
  - [ ] Touch interactions polish
  - [ ] Tablet layout optimization (icon-only nav)
  - [ ] Document preview on mobile
  - [ ] Bulk upload on mobile
- [ ] Loading states and skeletons (Shadcn Skeleton)
  - [ ] All list views
  - [ ] Document previews
  - [ ] Dashboard stats
  - [ ] Linear sync status
- [ ] Error handling and user feedback (Shadcn Toast/Alert)
  - [ ] Success toasts for actions
  - [ ] Error alerts with clear messages
  - [ ] **Duplicate filename dialog**
  - [ ] **Confirmation dialogs polish**
- [ ] Form validation and error messages
  - [ ] Real-time validation
  - [ ] Clear error states
  - [ ] Required field indicators
  - [ ] **Timezone validation**
  - [ ] **Portal subdomain validation** (unique, URL-safe)
- [ ] **Timezone handling polish**
  - [ ] Correct display format
  - [ ] Relative times ("2 hours ago")
  - [ ] Timezone selector UX
  - [ ] Edge case testing
- [ ] **Pagination UX refinements**
  - [ ] Smooth transitions
  - [ ] Preserve filters when paginating
  - [ ] localStorage persistence
- [ ] Micro-interactions and subtle animations
  - [ ] Button hover states
  - [ ] Card transitions
  - [ ] Modal animations
  - [ ] Toast notifications
- [ ] Accessibility improvements
  - [ ] Keyboard navigation
  - [ ] ARIA labels
  - [ ] Focus management
  - [ ] Color contrast (WCAG 2.1 AA)
- [ ] Performance optimization
  - [ ] Code splitting
  - [ ] Lazy loading
  - [ ] Image optimization
  - [ ] Database query optimization
  - [ ] **Linear API call optimization**

**Estimated Hours**: 50-70 hours

---

### Phase 6: Testing & Deployment (Week 11-12)
**Deliverables**:
- [ ] End-to-end testing
  - [ ] **Admin workflows**
    - [ ] Google OAuth login
    - [ ] Create/edit/archive clients (with timezone)
    - [ ] Generate unique portal URLs
    - [ ] Add/edit/delete client notes
    - [ ] View activity log with filters
    - [ ] Bulk document upload
    - [ ] Duplicate filename handling
    - [ ] Create client-level and project-level updates
  - [ ] **Client workflows**
    - [ ] Access unique portal URL
    - [ ] Magic link authentication
    - [ ] View dashboard (all timestamps in client TZ)
    - [ ] Navigate with left-side nav (mobile collapse)
    - [ ] View tasks with labels/tags (NO comments)
    - [ ] Filter and paginate documents
    - [ ] Preview PDF only (native browser, no image preview)
    - [ ] Download documents
    - [ ] View project + client-level updates
    - [ ] Filter updates by project
  - [ ] **File uploads**
    - [ ] Single file upload
    - [ ] Bulk upload (10 files)
    - [ ] Duplicate detection
    - [ ] Progress indicators
    - [ ] Preview PDF/images
  - [ ] **Authentication flows**
    - [ ] Google OAuth (admin)
    - [ ] Magic links (client)
    - [ ] Session expiry (30-day admin, 7-day client)
    - [ ] Logout
  - [ ] **Linear sync functionality**
    - [ ] 1:1 project mapping enforcement
    - [ ] Initial sync (tasks, labels, tags ONLY - NO comments)
    - [ ] Webhook real-time updates (tasks, labels, tags, archive)
    - [ ] Manual sync trigger
    - [ ] Subtasks completely ignored
    - [ ] Archive handling (auto-archive portal project)
    - [ ] Labels without colors (grayish default)
    - [ ] Sync error scenarios
    - [ ] Sync logs
  - [ ] **Timezone handling**
    - [ ] Client timezone display
    - [ ] Agency timezone display
    - [ ] Relative times
    - [ ] Date formatting
- [ ] Bug fixes and issue resolution
- [ ] Performance testing
  - [ ] Database query optimization
  - [ ] Linear API call optimization
  - [ ] Pagination performance
  - [ ] Large file uploads
  - [ ] 20+ concurrent clients
- [ ] Security audit
  - [ ] Google OAuth implementation
  - [ ] Linear API key encryption
  - [ ] Webhook signature verification
  - [ ] File upload validation
  - [ ] Signed URLs security
  - [ ] XSS prevention
  - [ ] SQL injection prevention
  - [ ] Rate limiting
- [ ] Accessibility testing
  - [ ] Keyboard navigation
  - [ ] Screen reader compatibility
  - [ ] Color contrast (WCAG 2.1 AA)
  - [ ] Focus management
- [ ] Browser and device testing
  - [ ] Chrome/Edge/Firefox/Safari (latest 2 versions)
  - [ ] Mobile Safari (iOS 15+)
  - [ ] Chrome Mobile (Android 10+)
  - [ ] Tablet views (iPad, Android tablets)
- [ ] Deployment to production
  - [ ] Vercel deployment
  - [ ] Database migration (Supabase)
  - [ ] Environment variables
    - [ ] Google OAuth credentials
    - [ ] Linear webhook secret
    - [ ] Vercel Blob token
    - [ ] Database URL
  - [ ] Domain setup (unique portal URL routing)
  - [ ] Linear webhook configuration
  - [ ] Vercel Blob setup
- [ ] Documentation
  - [ ] **Admin user guide** (with screenshots)
    - [ ] Google OAuth setup
    - [ ] Client creation (with timezone)
    - [ ] Unique portal URLs
    - [ ] Client notes usage
    - [ ] Linear integration setup
    - [ ] Project mapping (1:1)
    - [ ] Bulk document upload
    - [ ] Activity log navigation
  - [ ] **Client user guide** (with screenshots)
    - [ ] Accessing unique portal URL
    - [ ] Magic link login (1-hour login, 24-hour invite)
    - [ ] Left-side navigation (mobile, tablet, desktop)
    - [ ] Viewing tasks (labels, tags - NO comments)
    - [ ] Filtering documents (by type and project)
    - [ ] Previewing files (PDF only, native browser)
  - [ ] **Technical documentation**
    - [ ] Architecture overview
    - [ ] Database schema
    - [ ] API endpoints
    - [ ] Linear integration architecture
    - [ ] Timezone handling
    - [ ] Google OAuth setup
    - [ ] Vercel Blob setup
    - [ ] Deployment guide
    - [ ] Troubleshooting guide

**Estimated Hours**: 60-80 hours

---

## 6. Total Time & Cost Estimates

### 6.1 Development Time
| Phase | Duration | Hours |
|-------|----------|-------|
| Phase 1: Foundation | 2 weeks | 50-70 |
| Phase 2: Admin Core | 2 weeks | 80-100 |
| Phase 3: Linear Integration & Content | 2 weeks | 90-120 |
| Phase 4: Client Portal Frontend | 2 weeks | 80-100 |
| Phase 5: UI Polish & Refinements | 2 weeks | 50-70 |
| Phase 6: Testing & Deployment | 2 weeks | 60-80 |
| **Total** | **12 weeks** | **410-540 hours** |

**Note**: Increased hours reflect additional features including:
- Google OAuth authentication
- Activity log system
- Client notes (private, admin-only)
- Bulk document upload with duplicate detection
- Timezone handling (client and agency timezones)
- Unique portal URLs per client
- Task labels/tags/comments from Linear
- Client-level and project-level updates
- Confirmation dialogs and empty states
- Custom 404/500 error pages
- PDF/image preview
- Pagination with selectable page sizes

### 6.2 Cost Estimate (Offshore Development)
**Developer Rate**: $50-70/hour (senior full-stack developer)

| Scenario | Hours | Rate | Total Cost |
|----------|-------|------|------------|
| Low Estimate | 410 hours | $50/hour | **$20,500** |
| Mid Estimate | 475 hours | $60/hour | **$28,500** |
| High Estimate | 540 hours | $70/hour | **$37,800** |

**Recommended Budget**: $26,000 - $32,000

**Budget Comparison**:
- Original Stage 1 estimate: $21,000 - $26,000
- Updated Stage 1 estimate: $26,000 - $32,000
- **Increase**: ~$5,000 - $6,000 (reflects 30% more features)

### 6.3 Infrastructure Costs (Monthly)
| Service | Purpose | Cost |
|---------|---------|------|
| Vercel Pro | Hosting | $20 |
| Supabase Pro | Database | $25 |
| Vercel Blob Storage | File Storage (beyond 10GB free) | $6 (for ~50GB) |
| Resend | Email (magic links) | $20 |
| Domain | Custom Domain | $15/year (~$1.25/month) |
| **Total** | | **~$71-72/month** |

**Notes**:
- Vercel Blob includes 10GB free, then $0.15/GB
- Est. 50GB usage = ~$6/month (40GB × $0.15)
- Cloudflare CDN not needed (Vercel Blob has CDN built-in)

---

## 7. Technical Specifications

### 7.1 API Endpoints

**Admin API**
```
POST   /api/admin/clients          - Create client (with unique portal URL)
GET    /api/admin/clients          - List all clients (with pagination)
GET    /api/admin/clients/:id      - Get client details
PUT    /api/admin/clients/:id      - Update client (admin only)
DELETE /api/admin/clients/:id      - Archive client (with confirmation)

GET    /api/admin/clients/:id/notes        - Get client notes
POST   /api/admin/clients/:id/notes        - Create client note
PUT    /api/admin/clients/:id/notes/:noteId - Update client note
DELETE /api/admin/clients/:id/notes/:noteId - Delete client note

POST   /api/admin/projects         - Create project (with optional Linear mapping)
GET    /api/admin/projects         - List all projects
PUT    /api/admin/projects/:id     - Update project
DELETE /api/admin/projects/:id     - Delete project (with confirmation)

GET    /api/admin/linear/config    - Get Linear configuration
PUT    /api/admin/linear/config    - Update Linear API key & team (encrypted with crypto)
GET    /api/admin/linear/teams     - Fetch Linear teams
GET    /api/admin/linear/projects  - Fetch unmapped Linear projects (1:1 enforcement)
POST   /api/admin/linear/map       - Map Linear project to client (strict 1:1 enforced)
POST   /api/admin/linear/sync      - Trigger manual sync (tasks, labels, tags only - NO comments)
GET    /api/admin/linear/logs      - Get sync logs (paginated)
POST   /api/webhooks/linear        - Linear webhook receiver (tasks, labels, tags, archive - NO comments)

POST   /api/admin/updates          - Create update (project or client-level)
GET    /api/admin/updates          - List updates (with filters, pagination)
PUT    /api/admin/updates/:id      - Update update
DELETE /api/admin/updates/:id      - Delete update (with confirmation)

POST   /api/admin/documents        - Upload document (single or bulk)
POST   /api/admin/documents/bulk   - Bulk upload (up to 10 files)
GET    /api/admin/documents        - List documents (with filters, pagination)
DELETE /api/admin/documents/:id    - Delete document (with confirmation)
POST   /api/admin/documents/check-duplicate - Check for duplicate filename

GET    /api/admin/activity         - Get activity log (with filters, pagination)
POST   /api/admin/activity         - Log activity (internal, auto-triggered)

GET    /api/admin/settings         - Get agency settings (timezone, etc.)
PUT    /api/admin/settings         - Update agency settings
```

**Client API**
```
GET    /api/client/dashboard       - Get dashboard data (timezone-aware, all dates in client TZ)
GET    /api/client/projects        - List client projects (active projects typically 1, can be multiple)
GET    /api/client/projects/:id    - Get project details (with tasks, updates, documents, timezone-aware)

GET    /api/client/tasks           - List all tasks from Linear (with pagination, filters, labels/tags)
GET    /api/client/tasks/:id       - Get task details (description, labels, tags, due date - NO comments)

GET    /api/client/documents       - List documents (with filters, pagination, timezone-aware)
                                   - Query params: ?type=invoice|contract|file|all&project_id=123&page=1&limit=25
GET    /api/client/documents/:id   - Get document download URL (signed URL, 1-hour expiry)
GET    /api/client/documents/:id/preview - Preview document (PDF & images only)

GET    /api/client/updates         - List updates (project + client-level, with filters, pagination)
                                   - Query params: ?project_id=123&page=1&limit=25
GET    /api/client/updates/:id     - Get update details

GET    /api/client/profile         - Get client profile (read-only, includes timezone)
```

**Auth API**
```
GET    /api/auth/google            - Initiate Google OAuth (admin)
GET    /api/auth/google/callback   - Google OAuth callback (admin)
POST   /api/auth/magic-link        - Send magic link (client)
GET    /api/auth/verify            - Verify magic link token (client)
POST   /api/auth/logout            - Logout (admin or client)
GET    /api/auth/session           - Get current session info
```

### 7.2 Security Requirements

**Authentication**
- JWT tokens with 24-hour expiry (admin)
- Magic link tokens with 15-minute expiry (client)
- Secure cookie-based sessions
- CSRF protection

**Authorization**
- Admin routes protected by middleware
- Client routes protected by session validation
- Row-level security for client data
- API rate limiting (100 requests/minute)

**Data Protection**
- All passwords hashed with bcrypt (cost factor: 12)
- Environment variables for sensitive data
- HTTPS only in production
- SQL injection prevention via Prisma
- XSS prevention via input sanitization

**File Upload Security**
- File type validation (whitelist)
- File size limits (50MB max)
- Virus scanning (optional but recommended)
- Signed URLs for downloads (expiry: 1 hour)
- No direct file access

### 7.3 Performance Requirements

**Response Times**
- API responses: <200ms (p95)
- Page load: <1.5s (p95)
- File download initiation: <500ms

**Scalability**
- Support 20 concurrent clients initially
- Database connection pooling
- Efficient query optimization (indexes)
- CDN for static assets
- Image optimization (Next.js Image)

**Caching Strategy**
- Static pages cached at CDN
- API responses cached (Redis - future)
- Database query caching (Prisma)
- Browser caching for assets

---

## 8. Quality Assurance

### 8.1 Testing Strategy

**Unit Testing**
- Critical business logic functions
- API route handlers
- Utility functions

**Integration Testing**
- API endpoint testing
- Database operations
- File upload/download flows

**E2E Testing** (Optional but recommended)
- Admin user flows
- Client user flows
- Critical paths (create client → upload document → client views)

**Manual Testing Checklist**

**Admin Panel**:
- [ ] Admin can login with Google OAuth (Mia only in Stage 1)
- [ ] Admin can create client with timezone and unique portal URL (portal.storespark.co/client-name)
- [ ] Portal subdomain cannot be changed after creation
- [ ] Email validation is format check only (no verification)
- [ ] Admin can edit client information (admin only can edit, not clients)
- [ ] Admin can archive client (with confirmation dialog, never hard deleted)
- [ ] Admin can add/edit/delete private client notes (no character limit)
- [ ] Admin can assign client notes to specific projects
- [ ] Admin can pin important client notes
- [ ] Admin can view activity log with filters and pagination (kept forever, includes reads and errors)
- [ ] Admin can export activity log to CSV
- [ ] Admin can create/edit/delete projects (with confirmation dialogs)
- [ ] Project deletion untying documents (remain at client level)
- [ ] Admin can configure Linear integration (encrypted API key, team)
- [ ] Admin can map Linear projects to clients (strict 1:1 enforced)
- [ ] System shows only unmapped Linear projects
- [ ] Admin can trigger manual Linear sync
- [ ] **Linear tasks, labels, tags sync automatically via webhook (NO comments)**
- [ ] **Linear subtasks are completely ignored**
- [ ] **Archived Linear projects auto-archive portal projects**
- [ ] **Sync all Linear issues regardless of project size**
- [ ] **Labels without colors display with grayish default**
- [ ] Sync logs show success/failure status with pagination
- [ ] Admin can upload single document (with duplicate detection, case-insensitive)
- [ ] Admin can bulk upload documents (up to 10 files, mixed types allowed)
- [ ] **>10 files: Reject all with error message**
- [ ] **Some files fail: Upload successful ones, show error for failed**
- [ ] **50 MB limit: Prevent upload with clear error message before upload**
- [ ] Duplicate filename dialog appears per file (keep both with (2) or replace)
- [ ] **Document deletion: 30-day recycle bin, then hard delete**
- [ ] Admin can create client-level updates (no project association)
- [ ] Admin can create project-specific updates
- [ ] **Rich text editor: Bold, italic, underline, strike, H1-H3, bullets, numbers, links, images, videos, GIFs, YouTube**
- [ ] **Copy from Word preserves styles (headings, paragraphs)**
- [ ] **Client notes editor: Simpler (bold, italic, lists, links only)**
- [ ] Admin can preview PDF only (native browser viewer, no image preview in Stage 1)
- [ ] All timestamps display in agency timezone using Luxon
- [ ] Confirmation dialogs appear for all destructive actions
- [ ] Empty states show for all empty sections
- [ ] **No search functionality in Stage 1**

**Client Portal**:
- [ ] Client can access unique portal URL (portal.storespark.co/client-subdomain)
- [ ] Client can authenticate via magic link (1-hour login, 24-hour invite, single-use)
- [ ] **Expired link redirects to login with "Link expired" message**
- [ ] **Sliding session expiry (7-day, no warnings, never expires during activity)**
- [ ] Client can navigate using left-side vertical nav
- [ ] Left-side nav collapses on mobile (hamburger menu)
- [ ] Left-side nav shows icon-only on tablet
- [ ] Client dashboard shows all active projects (not_started + in_progress)
- [ ] **Clients never see archived projects**
- [ ] Client dashboard displays quick stats
- [ ] All timestamps display in client's timezone using Luxon
- [ ] Client can view projects with status badges (not_started, in_progress, completed)
- [ ] Client can view Linear tasks with labels/tags as badges
- [ ] **NO label filtering in Stage 1 (can view, cannot filter)**
- [ ] **NO task comments** (comments not synced from Linear)
- [ ] **NO comment count indicator**
- [ ] Client can filter tasks by status and project
- [ ] Client can paginate tasks (10, 25, 50 selectable, max 50)
- [ ] Client can view all documents (client-level + project-specific)
- [ ] Client can filter documents by type (invoice, contract, file, all)
- [ ] Client can filter documents by project (all, specific, client-level only)
- [ ] **No search functionality in Stage 1**
- [ ] **Client can preview PDF only** (native browser viewer)
- [ ] **NO image preview lightbox** in Stage 1
- [ ] Client can download documents (signed URLs, 1-hour expiry)
- [ ] Client can paginate documents (10, 25, 50 selectable, max 50)
- [ ] Client can view all updates (project + client-level mixed)
- [ ] Project-specific updates show project badge
- [ ] Client can filter updates by project (all, specific, client-level only)
- [ ] Client can paginate updates (10, 25, 50 selectable, max 50)
- [ ] Rich text content renders correctly (bold, italic, underline, strike, headings, lists, links, images, videos, GIFs, YouTube)
- [ ] Empty states show when no data available

**General**:
- [ ] Responsive design works on mobile (320px-767px)
- [ ] Tablet layout optimized (768px-1023px)
- [ ] Desktop layout works (1024px+)
- [ ] Touch interactions work on mobile
- [ ] All forms validate properly with real-time feedback
- [ ] Required field indicators display
- [ ] Timezone selector works correctly
- [ ] Portal subdomain validation (unique, URL-safe)
- [ ] Error states display correctly with clear messages
- [ ] Success toasts appear for completed actions
- [ ] Loading states and skeletons show during operations
- [ ] Pagination preserves filters when changing pages
- [ ] Page size preference saves to localStorage
- [ ] UI follows design system (black/white, no purple)
- [ ] Custom 404 page displays for not found routes
- [ ] Custom 500 page displays for server errors
- [ ] All confirmation dialogs function properly
- [ ] All empty states show appropriate CTAs
- [ ] Keyboard navigation works throughout
- [ ] Focus management is correct
- [ ] Color contrast meets WCAG 2.1 AA
- [ ] ARIA labels present and correct

### 8.2 Browser Support
- Chrome/Edge (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Mobile Safari (iOS 15+)
- Chrome Mobile (Android 10+)

---

## 9. Deployment & DevOps

### 9.1 Environments
- **Development**: Local development
- **Staging**: Vercel preview deployments
- **Production**: Vercel production

### 9.2 CI/CD Pipeline
- Automatic deployments on `main` branch push
- Preview deployments for pull requests
- Automated testing (if implemented)
- Database migrations via Prisma

### 9.3 Monitoring & Logging
- Error tracking: Sentry
- Analytics: Vercel Analytics
- Uptime monitoring: UptimeRobot (free tier)
- Application logs: Vercel logs

### 9.4 Backup Strategy
- Database: Daily automated backups (Supabase)
- File storage: Vercel Blob (automatic redundancy and backups)
- Configuration: Version controlled in Git

---

## 10. Documentation Deliverables

### 10.1 Technical Documentation
- [ ] System architecture diagram
- [ ] Database schema documentation
- [ ] API endpoint documentation
- [ ] Environment variables list
- [ ] Deployment guide
- [ ] Troubleshooting guide

### 10.2 User Documentation
- [ ] Admin user guide (with screenshots)
  - **How to login with Google OAuth**
  - **How to create a client** (with timezone selection and unique portal URL)
  - **How to manage client notes** (add, edit, pin, delete)
  - **How to view activity log** (filters, pagination, export)
  - How to configure Linear integration (API key, team selection)
  - **How to map Linear projects to clients** (1:1 mapping rules)
  - How to trigger manual sync
  - How to troubleshoot sync issues
  - **How to handle archived Linear projects**
  - **How to upload single documents** (with type selection)
  - **How to bulk upload documents** (up to 10 files)
  - **How to handle duplicate filenames** (keep both / replace)
  - **How to create client-level updates** (visible to all projects)
  - **How to create project-specific updates**
  - How to use rich text editor (formatting + images)
  - **How to preview documents** (PDF and images)
  - **How to understand timezone handling** (agency timezone)
- [ ] Client user guide (with screenshots)
  - **How to access unique portal URL**
  - How to login via magic link (1-hour login, 24-hour invite, single-use)
  - **How to navigate using left-side navigation** (mobile, tablet, desktop)
  - How to view dashboard (all active projects, never archived)
  - How to view project progress (task completion)
  - **How to check task status** (with labels, tags - NO comments)
  - **How to filter and paginate tasks** (by status and project)
  - **How to view all documents** (client-level + project-specific)
  - **How to filter documents** (by type and project)
  - **How to preview documents** (PDF only, native browser - no image preview)
  - How to download documents (signed URLs)
  - **How to view updates** (project + client-level mixed)
  - **How to filter updates by project**
  - **How to understand timezone display** (client timezone using Luxon)

---

## 11. Future Considerations (Stage 2+)

### 11.1 Features Deferred to Later Stages
- Multi-agency support and user permissions
- Team member management
- White-labeling and custom branding (logo, colors, fonts)
- Unified messaging (WhatsApp, Messenger, Email)
- Automated testimonial collection
- Payment processing
- Time tracking
- Advanced integrations (QuickBooks, Zapier, Asana, ClickUp)
- Bi-directional Linear sync (create tasks from portal)
- API for third-party integrations
- Client-to-agency messaging
- Notification system (email, push)
- Mobile native apps

### 11.2 Technical Debt to Address Later
- Implement comprehensive test coverage
- Add Redis caching layer
- Implement real-time updates (WebSockets)
- Add full-text search (Algolia/Meilisearch)
- Implement audit logging
- Add advanced analytics

---

## 12. Risks & Mitigation

### 12.1 Technical Risks
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| File storage costs exceed budget | Medium | Low | Implement file size limits, monitor usage |
| Performance issues with multiple clients | High | Medium | Optimize queries, implement pagination |
| Security vulnerabilities | High | Low | Security audit, follow OWASP guidelines |
| Third-party service downtime | Medium | Low | Choose reliable providers, implement retry logic |
| Developer availability | High | Medium | Clear documentation, modular architecture |

### 12.2 Project Risks
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Scope creep | High | High | Strict scope adherence, change control process |
| Timeline delays | Medium | Medium | Buffer time in estimates, weekly check-ins |
| Budget overrun | Medium | Medium | Fixed-price contract, milestone-based payments |
| Feature gaps discovered late | Medium | Medium | Early user testing, iterative feedback |

---

## 13. Success Metrics

### 13.1 Technical Metrics
- ✅ All core features functional
- ✅ 95%+ uptime
- ✅ <2s page load time
- ✅ Zero critical security vulnerabilities
- ✅ Mobile responsive (all breakpoints)

### 13.2 Business Metrics
- ✅ Agency owner can manage 10+ clients efficiently
- ✅ Client onboarding time <5 minutes
- ✅ Clients can access portal without support
- ✅ Professional appearance (user feedback)
- ✅ Platform used weekly by clients

---

## 14. Next Steps

### 14.1 Immediate Actions (This Week)
1. **Review and approve this scope document**
2. **Prioritize any changes or additions**
3. **Set up project repository and tooling**
4. **Hire/onboard development team**
5. **Schedule weekly check-in meetings**

### 14.2 Week 1 Kickoff
1. Development environment setup
2. Database schema finalization
3. Design system and component library setup
4. First milestone planning

### 14.3 Ongoing
- Weekly progress reviews
- Bi-weekly demos of completed features
- Continuous feedback incorporation
- Documentation updates

---

## Appendix A: Technology Rationale

### Why Next.js?
- Full-stack framework (frontend + API)
- Excellent performance with SSR/SSG
- Built-in image optimization
- Great developer experience
- Easy deployment on Vercel
- Strong TypeScript support

### Why PostgreSQL?
- Reliable and proven
- Excellent for relational data
- Strong consistency guarantees
- Rich ecosystem
- Supports JSON for flexible data
- Great performance

### Why Prisma?
- Type-safe database client
- Auto-generated types
- Migration system
- Great developer experience
- Active community
- Excellent documentation

### Why Vercel?
- Zero-config deployments
- Automatic HTTPS
- Global CDN
- Preview deployments
- Excellent Next.js integration
- Generous free tier

---

## Appendix B: Design References

### Admin Panel Inspiration
- Linear (clean, minimal UI with excellent information architecture)
- Notion (flexible content management)
- Stripe Dashboard (clarity and information density)

### Client Portal Inspiration
- Linear (left-side navigation, clean task views)
- Vercel Dashboard (minimalistic black/white design)
- GitHub (clean, functional UI with excellent hierarchy)
- Tailwind UI (component patterns and layouts)

### Design System Inspiration
- **Shadcn/ui**: Component library and design patterns
- **Radix UI**: Accessible component primitives
- **Linear Design System**: Minimalistic, black/white aesthetic
- **Vercel**: Clean, modern, high-contrast design

### UI/UX Principles
- Mobile-first design
- Progressive disclosure (don't overwhelm)
- Clear visual hierarchy
- Consistent spacing and typography (8px grid system)
- Accessible color contrast (WCAG 2.1 AA)
- Loading and error states for all actions
- **Black and white** color scheme with minimal accents
- Generous white space
- Subtle micro-interactions

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-10 | Initial Draft | Complete Stage 1 scope defined |
| 1.1 | 2025-01-10 | Updated | Removed branding features, added Linear integration, specified Shadcn/ui design system, added left-side vertical navigation |
| 1.2 | 2025-01-10 | Major Update | **Comprehensive update incorporating 15 clarification answers**: Google OAuth for admin, unique portal URLs per client, timezone handling (client + agency), 1:1 Linear project mapping, sync labels/tags/comments, ignore subtasks, client notes system, activity log, bulk document upload, duplicate filename handling, confirmation dialogs, empty states, custom 404/500 pages, pagination system, client-level and project-level updates, PDF/image preview, all API endpoints updated, user flows expanded, development phases revised, testing checklist expanded, cost estimates updated to $26K-$32K (410-540 hours) |
| 1.3 | 2025-01-11 | Major Update | **Comprehensive refinement incorporating 30+ clarifications**: Domain changed to storespark.co, path-based routing (portal.storespark.co/client-name), removed ALL comment syncing (Linear comments stay in Linear), magic link durations (1hr login, 24hr invite, single-use), sliding session expiry (no warnings to users), Luxon library for timezone handling, application-level encryption for Linear API key (crypto lib, env var), file type whitelist (PDF/JPEG/PNG/Word/Excel/ZIP/TXT/CSV/MD), duplicate handling (per client, case-insensitive, dialog per file), bulk upload rules (max 10 files, reject all if >10, upload successful if some fail), 50 MB limit (prevent before upload with clear error), 30-day recycle bin for documents, rich text editor specs (bold/italic/underline/strike/H1-H3/bullets/numbers/links/images/videos/GIFs/YouTube/Word paste), client notes (simpler editor: bold/italic/lists/links, no character limit, assignable to projects), project statuses (not_started/in_progress/completed/archived with definitions), activity log retention (keep forever, never delete, log reads and errors), search removed from Stage 1, email validation (format check only, no verification), label handling (grayish default if no color, view but no filtering), subdomain immutability after creation, PDF preview only (native browser, no image lightbox in Stage 1), testing checklist expanded with all new specifications |

*This document is a living document and may be updated as requirements evolve. All changes should be documented in the version history and require stakeholder approval.*
