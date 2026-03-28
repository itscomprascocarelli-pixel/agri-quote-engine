# AgriFlow — Agricultural ERP

## Overview
Full-stack multi-farm agricultural ERP with per-farm data isolation, JWT authentication, advanced 4-scenario AI quotation engine, purchase request printing/PDF, and intelligent supplier-type analysis.

## Tech Stack
- **Frontend**: React + Vite + TailwindCSS v4 + Zustand + Wouter + TanStack Query + Recharts
- **Backend**: Node.js + Express + TypeScript (tsx)
- **Database**: PostgreSQL + Drizzle ORM + drizzle-zod
- **Auth**: JWT (jsonwebtoken + bcryptjs)
- **Real-time**: WebSocket (ws) with auto-query invalidation hook

## Architecture

### Authentication
- JWT tokens stored in localStorage (`agriflow_token`)
- Role-based access: `ADMIN_MASTER`, `GERENTE_FAZENDA`, `COMPRADOR`, `SOLICITANTE`, `ESTOQUISTA`
- **Full access** (all screens): `ADMIN_MASTER` and `COMPRADOR`
- **canViewAllFarms** (multi-farm consolidated view): `ADMIN_MASTER` and `COMPRADOR` only
- `GERENTE_FAZENDA`: Dashboard, Requisições, Pedidos de Compra, Estoque, Configurações
- `SOLICITANTE`: Dashboard, Requisições, Configurações
- `ESTOQUISTA`: Dashboard, Pedidos de Compra, Catálogo de Produtos, Estoque, Configurações
- Per-farm data isolation enforced at API layer
- Middleware: `requireAuth` + `requireRole(...roles)`
- Default demo: `admin@agriflow.com` / `admin123`
- New user default password: `agriflow123`

### Companies & Farms
- `companies` table: `id, name, cnpj, phone, email, website, address` — top-level legal entities
- `farms` table: `companyId` FK → companies (nullable) — one company can own many farms
- When generating OCs: company data takes precedence over farm-level data in the buyer block
- Settings → Dados da Empresa: full CRUD for companies + farm assignment per company (ADMIN_MASTER only)

### Key Files
- `shared/schema.ts` — Drizzle ORM schema (all tables + Zod types)
- `server/db.ts` — PostgreSQL connection via drizzle
- `server/auth.ts` — JWT sign/verify + bcrypt hash/compare + middleware
- `server/storage.ts` — All CRUD operations (approveQuotationAndGenerateOrders, updatePurchaseOrder auto-inventory, getSupplierPerformance)
- `server/routes.ts` — Express API routes + WebSocket server (ws)
- `server/seed.ts` — Seeds farms, users, products, suppliers on first boot
- `client/src/store/app.ts` — Zustand store (auth, farm selection, token)
- `client/src/lib/queryClient.ts` — TanStack Query with JWT Bearer token injection
- `client/src/hooks/useRealtimeUpdates.ts` — WebSocket hook auto-invalidating queries

### Quotation Engine (Core Feature)
1. Create quotation → add items (product + quantity)
2. Register supplier prices per item (auto-saves to price_history)
3. Run AI analysis: 4 scenarios — MENOR_PRECO, MENOR_PRAZO, MELHOR_FORNECEDOR, HIBRIDO
4. Approve: select/override supplier per item → auto-generates one PO per supplier
5. Auto-inventory ENTRADA created when PO status changes to ENTREGUE

### AI Scoring Algorithm (HIBRIDO mode)
- Price: 60% weight (lowest = best, normalized 0-1)
- Delivery: 20% weight (shortest = best)
- Supplier score: 20% weight (from supplier.totalScore field)
- Abnormal price detection: >15% deviation from average

### WebSocket Events
- `quotation:update` — status change
- `quotation:approved` — approval with PO count
- `quotation:price-update` — new price added
- `order:update` — PO status change
- `inventory:update` — inventory quantity changed

### API Endpoints (key)
- POST `/api/quotations/:id/items` — add item
- DELETE `/api/quotations/:id/items/:itemId` — remove item
- POST `/api/quotations/:id/prices` — upsert supplier price
- POST `/api/quotations/:id/analyze` — multi-scenario AI analysis
- POST `/api/quotations/:id/approve` — approve + auto-generate POs
- POST `/api/quotations/:id/reject` — reject quotation
- PATCH `/api/purchase-orders/:id` — update PO; if status=ENTREGUE, auto-creates inventory ENTRADA
- GET `/api/suppliers/:id` — supplier detail with performance radar metrics
- GET `/api/price-history/trends` — price evolution by product for charts
- GET `/api/dashboard?farmId=` — KPIs + category spend + recent quotations

## Pages
- `/` — Dashboard with KPIs + area chart + category bar chart
- `/requests` — Purchase requests (create, detail view, approve/reject/create-quotation actions)
- `/quotations` — Full quotation workflow (items / prices / AI / comparison tabs)
- `/orders` — Purchase orders with detail dialog showing items (approve → enviado → entregue flow)
- `/suppliers` — Supplier ranking with radar chart + slide-in detail panel
- `/price-history` — Price trend line charts + variation table
- `/inventory` — Stock position + movement history tab
- `/products`, `/farms`, `/users`, `/audit`, `/settings`

## Schema Field Notes (critical)
- `users.password` (NOT passwordHash) — column is `password` in schema
- `suppliers.scorePrice/scoreDelivery/scoreQuality/scoreConsistency/totalScore` — NOT priceScore etc.
- `suppliers.document` (NOT cnpj) — stores CNPJ/document number
- Quotation status: `DRAFT, EM_ANALISE, APROVADO, REJEITADO, CANCELADO, CONCLUIDO`
- PO status: `PENDENTE, APROVADO, ENVIADO, ENTREGUE, CANCELADO` (no AGUARDANDO)
- New quotations created with status `EM_ANALISE` (not DRAFT)
