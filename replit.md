# Contract Signing Application with Facial Recognition

## Overview
Full-stack contract signing application (React + Vite frontend, Express backend, PostgreSQL) that allows admins to create customizable contracts with shareable URLs for clients to sign using facial recognition. The application includes a fixed header on the verification page with configurable company branding.

## Project Status
✅ **FULLY FUNCTIONAL** - All core features implemented and tested

## Key Features
1. **Admin Dashboard** - Create and manage contracts with full customization
2. **Client-Facing Verification** - Facial recognition-based identity verification
3. **Customizable Branding** - Per-contract appearance customization including:
   - Verification page header with company logo, name, and custom background color
   - Footer text, colors, fonts, and layout options
   - Progress tracker customization
4. **Digital Signatures** - PDF generation and signature integration
5. **Database** - PostgreSQL with Drizzle ORM for type-safe queries

## Architecture
- **Frontend**: React with Vite, Tailwind CSS, Shadcn/UI components
- **Backend**: Express.js with TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Deployment**: Replit (Autoscale, port 5000)

## Recent Changes (Dec 24, 2025)
### Implemented Header Customization Feature
- **Added Database Fields** (4 new columns):
  - `verification_header_background_color` - Hex color for header background
  - `verification_header_logo_url` - Optional logo image URL
  - `verification_header_company_name` - Company name display text
  - `verification_background_color` - Main page background color

- **Updated Components**:
  - **VerificationFlow.tsx**: Renders sticky header at top with:
    - Company logo (optional) - left-aligned
    - Company name - bold white text
    - Custom background color
    - Position: sticky, top: 0, z-index: 100
  - **ClientContract.tsx**: Passes header props from contract data to VerificationFlow
  - Fixed `showBranding` initialization to only show branding screen when logoUrl or backgroundImage exists

- **Schema Updates**:
  - Updated `shared/schema.ts` with 4 new fields in contracts table
  - Updated Drizzle schema and Zod validation schemas
  - Ran `npm run db:push` to synchronize changes

### Testing Status
✅ **Header Rendering**: Verified working with test contract:
- Header appears at top of verification page
- Background color applies correctly (#FF6B35 tested - orange)
- Company name displays in white text
- Header stays sticky during page scroll
- No visual conflicts with page content

## File Locations
- Frontend: `client/src/` (React/Vite)
- Backend: `server/` (Express routes and business logic)
- Shared Types: `shared/schema.ts` (Drizzle + Zod schemas)
- Admin Panel: `client/src/pages/Admin.tsx`
- Client Page: `client/src/pages/ClientContract.tsx`
- Verification Component: `client/src/components/verification/VerificationFlow.tsx`

## Database
- PostgreSQL database accessible via DATABASE_URL env var
- Schema: Managed via Drizzle ORM with migrations (`npm run db:push`)
- Contracts table includes all customization fields

## Deployment
- **Build**: `npm run build`
- **Run**: `node dist/index.cjs`
- **Dev**: `npm run dev` (runs on port 5000, 0.0.0.0)
- Deployment configured for Autoscale on Replit

## User Preferences
- None explicitly documented yet

## Known Limitations
- Facial recognition requires appropriate hardware/WebGL support
- Header branding fields are optional (only render if at least one is provided)
