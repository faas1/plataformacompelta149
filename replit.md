# ExecutiveAI Pro - Replit Project Documentation

## Overview

ExecutiveAI Pro is a full-stack SaaS platform designed for comprehensive business management, offering AI-powered features. It includes an executive dashboard, Google Calendar integration, a Notion-style workspace, billing integration, and biometric authentication. The platform is production-ready and optimized for Replit deployment, aiming to provide a robust, all-in-one business management solution with significant market potential.

## User Preferences

- I prefer simple language
- I like functional programming
- I want iterative development
- Ask before making major changes
- I prefer detailed explanations
- Do not make changes to the folder Z
- Do not make changes to the file Y

## System Architecture

The application is built with a modern tech stack, featuring a React 18, TypeScript, Vite, Tailwind CSS, Radix UI, React Query, and Wouter frontend with PWA support. The backend is an Express.js and TypeScript API, utilizing PostgreSQL with Drizzle ORM, JWT authentication, multi-tenancy, background job queues, and robust security middleware. The system supports a unified multi-channel notification service (Push, Email, WhatsApp) with intelligent channel selection. UI/UX emphasizes a premium theme with glassmorphism, golden accents, and a customizable color scheme selector. The project structure separates frontend, backend, and shared code for modularity.

**Core Features:**
- Executive Dashboard for real-time business metrics.
- Client Management (CRM).
- Google Calendar synchronization with manual event creation.
- Manual meeting creation with Google Meet and in-person support.
- Notion-style Workspace with pages and databases.
- Billing with Pluggy.ai integration.
- JWT and optional biometric authentication.
- PWA with offline capabilities and Web Push notifications.
- Unified multi-channel notification system.
- Customizable color scheme selector.

**Technical Implementations:**
- Background job queues for async processing (emails, analytics, notifications, data-processing).
- Rate limiting on API endpoints.
- Multi-tenant architecture.
- Automatic monitoring and limit tracking.
- Redis caching (with in-memory fallback).
- Standardized desktop page headers.

**UI/UX Decisions:**
- Premium theme with glassmorphism and golden accents.
- Customizable color scheme selector for personalization.
- Consistent desktop page headers.

**Feature Specifications:**
- Support for multiple platforms running side-by-side (Dashboard, Form platform, Billing system).
- Dedicated integration area for a new "Formulário" platform with prepared files and routes.

## External Dependencies

- **Pluggy.ai:** Open Banking integration.
- **Supabase:** Workspace storage.
- **Google Calendar API:** Calendar integration.
- **Evolution API:** WhatsApp Business integration.
- **N8N:** Automation workflows.
- **Sentry:** Error monitoring.
- **Resend:** Email service.
- **PostgreSQL:** Primary database.

## Recent Changes

### October 28, 2025 - Fresh GitHub Import - Replit Environment Setup Complete ✅
- ✅ Successfully imported GitHub project to Replit
- ✅ PostgreSQL database auto-provisioned (DATABASE_URL configured)
- ✅ Installed all npm dependencies (843 packages via restore-after-import.sh)
- ✅ Database schema pushed successfully via Drizzle ORM (npm run db:push)
- ✅ Development workflow "Dev Server" configured on port 5000
- ✅ Frontend verified working (NEXUS Intelligence login page displays correctly)
- ✅ Backend integrated with Vite dev server (Express + Vite)
- ✅ Deployment configuration set (VM mode with npm build & npm start)
- ✅ Optimized .gitignore created for future exports (excludes node_modules, dist, logs)
- **Application Status:** ✅ Running successfully
  - Frontend: React + Vite on 0.0.0.0:5000 with allowedHosts: true (Replit proxy compatible)
  - Backend: Express.js on localhost (integrated with Vite middleware)
  - Database: PostgreSQL connected and schema initialized
  - Login credentials: daviemericko@gmail.com / 123456
  - Vite HMR: Configured for Replit proxy with REPLIT_DEV_DOMAIN
  - PWA: Service Worker registered successfully
  - Background Jobs: 4 queues initialized (emails, analytics, notifications, data-processing)
  - Optional services gracefully degraded (Supabase, Redis, Sentry, Resend)
  - Biometric authentication ready (WebAuthn support detected)
  - **Setup Method:** Used restore-after-import.sh for automated dependency installation
  - **Export Optimization:** .gitignore configured to exclude ~750MB of build artifacts

### October 28, 2025 - Supabase Integration Refactoring ✅⚠️
- ✅ **CONCLUÍDO:** Supabase agora usa APENAS credenciais da UI (/configuracoes)
  - Criado `server/lib/supabaseHelper.ts` com funções centralizadas
  - Criado `SUPABASE_SETUP.sql` para criação automática das tabelas
  - Criado `GUIA_SUPABASE_COMPLETO.md` com instruções passo a passo
  - Atualizado `server/routes/dashboard.ts` para usar helper
  - Atualizado `server/routes/clients.ts` para usar helper
  - Atualizado `server/routes/billing.ts` (endpoint /api/supabase/files)
  - TODAS as queries filtram por `tenant_id` (isolamento multi-tenant garantido)
  - getDashboardDataFromSupabase() REQUER tenantId (lança erro se ausente)
  - saveClientToSupabase() REQUER tenant_id no objeto
  - updateClientInSupabase() valida tenant_id com .eq()
  - DELETE valida tenant_id antes de deletar
  
- ⚠️ **PENDENTE - Autenticação das Rotas:**
  - Rotas principais estão SEM authenticateToken (modo desenvolvimento)
  - Fallback `clientId = '1'` permite acesso não autenticado
  - **Decisão necessária:** Adicionar auth obrigatória ou manter modo dev?
  - Afeta: GET /dashboard-data, GET/POST/PUT/DELETE /api/clients
  
- ⚠️ **PENDENTE - Migração de Features Secundárias:**
  - `server/lib/clientMonitor.ts` ainda usa getDynamicSupabaseClient
  - `server/routes/workspace.ts` ainda usa getDynamicSupabaseClient
  - Estas features NÃO afetam Dashboard/Clients principais
  - Migração futura recomendada para consistência