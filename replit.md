# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
-   **Frontend Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing (works with any printer without external software).

### Technical Implementations
-   **Backend Framework:** Express.js with TypeScript.
-   **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
-   **Form System:** Multi-page wizard for public forms with page-level validation, progress tracking, and customizable pages.
-   **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache. Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for individual and bulk compliance reports, with secure tenant isolation.
-   **CPF Compliance → WhatsApp Label Sync:** Automatic polling system that monitors CPF compliance status changes (approved/rejected) in Supabase Master and updates WhatsApp lead labels accordingly. Runs every 3 minutes via `cpfCompliancePoller.ts`, similar to the form submission sync pattern. Labels include "CPF aprovado" (Rosa) and "CPF reprovado" (Ciano/Turquesa).
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Printing System:** 100% browser-based printing for any printer (thermal, inkjet, laser) via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes, triggering the browser's print dialog. No external software required.
-   **Revendedora Feature Export System:** Comprehensive export configuration for the revendedora feature module, including all admin, reseller, and public pages, hooks, components, services, contexts, and layouts, integrated into the main application.

### System Design Choices
-   **Deployment Environment:** Node.js 20 on Replit.
-   **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
-   **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.

## Recent Changes
- **December 02, 2025:** Fixed Kanban Pipeline to Display Leads
  - **Issue:** Kanban board at `/kanban` was showing "Nenhum lead" (0 leads) in all columns
  - **Root Causes:**
    1. The route `/api/leads-pipeline` was registered AFTER the generic `/api` middleware that applies `requireTenant`, blocking all requests with 401 error
    2. The frontend was using `VITE_DEFAULT_TENANT_ID || 'default-tenant'` but leads were created with `tenant_id='system'`
  - **Fixes Applied:**
    1. Moved leads-pipeline route registration to BEFORE the generic `/api` middleware in `server/routes.ts` (line 72-80)
    2. In development mode, the leads-pipeline route now skips `requireTenant` since tenantId comes from URL parameter
    3. Added `VITE_DEFAULT_TENANT_ID=system` environment variable for the frontend
  - **Test Data:** Inserted 8 sample leads covering all pipeline stages (contato-inicial, formulario-enviado, formulario-aberto, formulario-incompleto, formulario-completo, formulario-aprovado, cpf-aprovado, reuniao-agendada)
  - **Result:** Kanban board now displays leads correctly across all 13 pipeline columns

- **December 02, 2025:** Implemented Unified Lead Pipeline System
  - **Feature:** Consolidated lead tracking across multiple stages from initial contact to consultant review
  - **Database Changes:**
    - Created `dados_cliente` table for meeting scheduling and tracking
    - Extended `leads` table with CPF fields (cpf, cpfNormalizado, cpfCheckId, cpfStatus, cpfCheckedAt)
    - Extended `leads` table with meeting fields (meetingId, meetingStatus, meetingScheduledAt)
    - Added `pipelineStatus` field with 13 stages for Kanban visualization
    - Created `unified_leads_pipeline` SQL view for consolidated data access
  - **API Endpoints:**
    - GET `/api/leads-pipeline/:tenantId` - Returns all leads with unified data from leads + meetings
    - GET `/api/leads-pipeline/:tenantId/stage/:stage` - Filter leads by pipeline stage
    - PATCH `/api/leads-pipeline/:leadId` - Update lead status, CPF, meeting, and pipeline fields
  - **Pipeline Stages (13):** contato-inicial → formulario-enviado → formulario-aberto → formulario-incompleto → formulario-completo → formulario-aprovado/reprovado → cpf-aprovado/reprovado → reuniao-pendente → reuniao-agendada → reuniao-completo → consultor
  - **Automatic Updates:**
    - `formSubmissionPoller` now updates leads' pipelineStatus based on form progress
    - `cpfCompliancePoller` now updates leads' cpfStatus and pipelineStatus on check completion
  - **Frontend:** KanbanPage.tsx updated with 13-column Kanban board displaying leads across all stages
  - **Result:** Leads automatically track through the entire sales pipeline from WhatsApp contact to consultant

- **December 02, 2025:** Enhanced CPF Compliance → WhatsApp Label Sync with Phone Number Support
  - **Feature:** Phone numbers are now saved in `cpf_compliance_results` table along with CPF consultation results
  - **Changes:**
    - Updated SQL schema for `cpf_compliance_results` to include `telefone` and `processado_whatsapp` columns
    - Modified `datacorpCompliance.ts` to pass `personPhone` in all 3 compliance save locations (new consultation, cached automation, cached manual)
    - CPFPoller uses dual-source strategy: checks phone from `cpf_compliance_results` first, falls back to `form_submissions` if not available
  - **Flow:** Form submission → CPF consultation → Save result with phone → Automatic WhatsApp label update every 3 minutes
  - **Result:** WhatsApp labels now update automatically based on CPF approval/rejection status using phone numbers from either table

- **December 02, 2025:** Fixed Supabase credentials tenant fallback
  - **Issue:** Frontend route `/api/config/supabase/credentials` returned 404 when user's tenant didn't have credentials
  - **Fix:** Added fallback chain in `getSupabaseCredentials()` function in `server/lib/credentialsDb.ts`:
    1. First tries user's specific tenant
    2. Falls back to tenant `system` (where Secrets are synced at startup)
    3. Falls back to environment variables (Secrets) as last resort
  - **Result:** All users now get Supabase credentials via fallback to `system` tenant, enabling workspace, forms, and dashboard features

- **December 02, 2025:** GitHub import successfully configured in Replit environment
  - Fresh clone setup completed from GitHub repository
  - Installed all npm dependencies (991 packages)
  - Installed PostgreSQL 17 tools for database management
  - PostgreSQL database automatically created by Replit
  - Applied database migrations (`npm run db:push`) - all tables created successfully (62 tables)
  - Generated and configured JWT_SECRET environment variable for authentication
  - Configured development workflow "Start application" on port 5000 with Vite + Express
  - Deployment configuration set to VM mode with `npm run build` and `npm start`
  - Application is fully operational and accessible via webview
  - All background services running: job queues, form sync, CPF polling, monitoring, alerting
  - System labels created automatically (9 WhatsApp labels for lead tracking)
  - Vite HMR properly configured for Replit proxy with `allowedHosts: ['all']`
  - Optional Supabase external integration available for configuration via `/configuracoes`
  - Integration sync at startup: Supabase Config and Evolution API Config synced from Secrets to database with tenant_id=system

- **December 02, 2025:** Fixed critical encryption bug in Supabase credentials
  - **Issue:** Supabase credentials were being saved WITHOUT encryption but read WITH decryption, causing WhatsApp label sync to fail
  - **Fix:** Modified `server/routes/credentials.ts` to encrypt Supabase URL and anon key before database insertion (matching Evolution API pattern)
  - **Backward compatibility:** Added fallback mechanism in `credentialsDb.ts` and `supabaseClient.ts` to handle legacy unencrypted data
  - **Result:** Credentials configured via `/configuracoes` now work correctly for all integrations

- **December 02, 2025:** Major navigation restructuring completed
  - **Admin functionality moved to Produto page:** All revendedora admin routes now accessible via `/produto/admin/*`
  - **Revendedora redirects to reseller dashboard:** Removed admin/reseller selection screen - goes directly to reseller dashboard
  - **Produto sidebar updated:** Added "Plataforma de Vendas" section with 9 admin navigation items (Dashboard, Produtos, Pedidos, Revendedores, Solicitações, Comissões, Analytics, Personalização, Gamificação)
  - **Clean separation:** Admin features in Produto, Reseller features in Revendedora
  - All 12 admin pages preserved under new routes with CompanyProvider context

## Current Status
- **Application State:** ✅ Running and fully operational
- **Server:** Express + Vite development server on port 5000
- **Database:** PostgreSQL configured with 45+ tables created
- **Authentication:** JWT_SECRET configured in environment variables
- **Default Login:** admin@example.com (password generated on first startup - check server logs)
- **Workflow:** "Start application" configured for webview on port 5000
- **Deployment:** Configured for VM deployment with `npm start`
- **Vite Config:** Already configured for Replit with `allowedHosts: ['all']` and proper HMR

## Replit Environment Configuration
The application is fully configured to run in the Replit environment:
- **Port 5000:** Frontend served via Vite development server with Express backend integration
- **Host Configuration:** Vite server binds to `0.0.0.0:5000` with `allowedHosts: ['all']` for Replit proxy compatibility
- **HMR (Hot Module Reload):** Configured to use WSS protocol with `REPLIT_DEV_DOMAIN` for seamless development
- **Database:** Uses Replit's built-in PostgreSQL (DATABASE_URL automatically configured)
- **Secrets Management:** JWT_SECRET and SESSION_SECRET properly configured
- **Build System:** TypeScript compilation with Vite, optimized code splitting for production

## Setup Instructions for New Users
1. The JWT_SECRET has been configured in environment variables
2. Database tables have been initialized automatically via `npm run db:push`
3. The workflow "Start application" is already configured and running
4. Access the application at the Replit webview URL
5. Login with admin@example.com (check server logs for generated password)
6. Optional: Configure additional integrations via the `/configuracoes` page

## Configured Integrations
The following integrations are already set up via secrets:
-   **Supabase Cliente:** ✅ Connected (12/12 tables verified) - for form data, workspace pages, and boards
-   **Evolution API:** ✅ Configured - for WhatsApp Business integration
-   **PostgreSQL:** ✅ Active - Replit's built-in database

## Optional Integrations (Can be configured via UI)
These integrations can be configured later through the `/configuracoes` interface:
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries
-   **Google Calendar API:** For synchronizing calendar events
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks
-   **Redis (e.g., Upstash):** Recommended for caching (currently using in-memory cache)
-   **Sentry:** For error monitoring and reporting
-   **Resend:** For email delivery services