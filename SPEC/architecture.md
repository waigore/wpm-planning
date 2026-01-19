# WPM Portfolio Planner - System Architecture

## 1. Introduction

The WPM Portfolio Planner is a portfolio visualization and planning tool that enables users to view, analyze, and track their investment portfolios across multiple brokers and asset types. The system is designed as a three-tier architecture with clear separation of concerns.

### System Components

- **wpm-web**: React-based single-page application (SPA) providing the user interface
- **wpm-backend**: Python FastAPI backend serving as the API layer
- **wpmv2**: Core portfolio management library serving as the domain layer

This document provides a high-level overview of the system architecture, focusing on inter-project interactions and system-wide design decisions. For detailed implementation specifications, refer to the per-project documentation:

- **wpm-web**: See `wpm-web/SPEC/spec.md` and `wpm-web/SPEC/ui/`
- **wpm-backend**: See `wpm-backend/SPEC/spec.md`
- **wpmv2**: See `wpmv2/SPEC/`

## 2. System Overview and Project Structure

The system follows a layered architecture where each project has a distinct role:

```mermaid
graph TB
    subgraph Frontend["wpm-web (React Frontend)"]
        UI[User Interface<br/>Material UI]
        Hooks[React Hooks<br/>State Management]
        API_Client[API Client<br/>Generated from OpenAPI]
    end
    
    subgraph Backend["wpm-backend (FastAPI API Layer)"]
        Routes[API Routes<br/>FastAPI Endpoints]
        Services[Service Layer<br/>Business Logic]
        Models[Pydantic Models<br/>API Schemas]
    end
    
    subgraph Domain["wpmv2 (Domain Library)"]
        Portfolio[Portfolio Management<br/>CompositePortfolio]
        Pricing[Price Service<br/>Price Fetching]
        Import[CSV Import<br/>Trade Processing]
        Asset[Asset Service<br/>Metadata]
    end
    
    UI --> Hooks
    Hooks --> API_Client
    API_Client -->|HTTP REST API| Routes
    Routes --> Services
    Services --> Models
    Services -->|Python Imports| Portfolio
    Services -->|Python Imports| Pricing
    Services -->|Python Imports| Import
    Services -->|Python Imports| Asset
```

### Project Descriptions

**wpm-web (Frontend)**
- **Technology Stack**: React 18, TypeScript, Material UI, Vite
- **Role**: User interface layer responsible for rendering, user interactions, and client-side state management
- **Communication**: REST API calls to wpm-backend using generated TypeScript client from OpenAPI specification
- **Key Features**: Authentication UI, portfolio visualization, performance charts, responsive design

**wpm-backend (API Layer)**
- **Technology Stack**: Python 3.13+, FastAPI, Pydantic, Uvicorn
- **Role**: API layer that exposes wpmv2 library functionality via REST endpoints, handles authentication, and manages request/response transformations
- **Communication**: HTTP REST API with frontend, Python library imports from wpmv2
- **Key Features**: JWT authentication, REST API endpoints, pagination, CSV import orchestration, OpenAPI generation

**wpmv2 (Domain Layer)**
- **Technology Stack**: Python 3.13+, pandas, parquet for caching
- **Role**: Core domain logic for portfolio management, trade processing, position calculations, price fetching, and caching
- **Communication**: Used as a Python library by wpm-backend
- **Key Features**: FIFO lot tracking, position calculations, price fetching with caching, CSV import, historical performance calculations

### Communication Patterns

- **Frontend ↔ Backend**: REST API over HTTP/HTTPS using JSON for request/response payloads
- **Backend ↔ Domain Library**: Direct Python imports and function calls (in-process)

## 3. Dependencies Between Projects

### 3.1 wpm-web → wpm-backend

**Dependency Mechanism**: OpenAPI specification

- **Contract Definition**: `wpm-backend/SPEC/openapi.json` (generated automatically at backend startup)
- **Frontend Location**: `wpm-web/SPEC/openapi.json` (should be synchronized with backend)
- **Code Generation**: TypeScript client generated using `openapi-typescript-codegen`
- **Generation Command**: `npm run generate:api` (runs `openapi-typescript-codegen --input ./SPEC/openapi.json --output ./src/api/client --client axios`)
- **Generated Code**: TypeScript types and API client in `wpm-web/src/api/client/`

**API Contract Details**:
- OpenAPI specification is generated from FastAPI application schema at startup
- Frontend regenerates client code when OpenAPI spec changes
- All API endpoints, request/response models, and authentication schemes are defined in the spec

**Usage Pattern**:
```typescript
// Frontend uses generated client
import { DefaultService } from '../api/client';
const response = await DefaultService.getPortfolioAllGet(params);
```

### 3.2 wpm-backend → wpmv2

**Dependency Mechanism**: Python package dependency via Git

- **Package Declaration**: `waiz-wpm @ git+https://github.com/waigore/wpmv2.git@dev` in `wpm-backend/pyproject.toml`
- **Installation**: Managed by `uv` (or `pip`) during backend setup
- **Import Pattern**: Direct Python imports (e.g., `from wpm import importer`, `from wpm.portfolio import CompositePortfolio`)

**Key Dependencies**:

| wpmv2 Module | Usage in Backend | Purpose |
|--------------|------------------|---------|
| `wpm.importer.import_csv_files()` | `wpm_backend/utils/startup.py` | Import CSV trade files at startup |
| `wpm.portfolio.CompositePortfolio` | `wpm_backend/services/portfolio_service.py` | Portfolio aggregation and position calculations |
| `wpm.portfolio.get_historical_performance()` | `wpm_backend/utils/startup.py` | Calculate performance history |
| `wpm.pricing.PriceService` | Throughout backend | Fetch current and historical prices with caching |
| `wpm.asset.AssetService` | `wpm_backend/api/routes.py` | Retrieve asset metadata (name, sector, etc.) |
| `wpm.models` | Throughout backend | Domain models (Trade, Position, Lot, etc.) |

**Dependency Flow**:
```mermaid
graph LR
    A[wpm-web] -->|OpenAPI Spec| B[wpm-backend]
    B -->|Python Package<br/>Git Dependency| C[wpmv2]
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#e8f5e9
```

## 4. Component Interactions: Portfolio Overview Example

This section illustrates the component interactions using the Portfolio Overview page as a concrete example.

### 4.1 Sequence Flow

When a user navigates to the Portfolio Overview page, the following sequence occurs:

```mermaid
sequenceDiagram
    participant User
    participant UI as PortfolioOverview<br/>(React Page)
    participant Hook as usePortfolio<br/>(React Hook)
    participant Service as portfolioService<br/>(TypeScript Service)
    participant API as Generated API Client
    participant Route as FastAPI Route<br/>/portfolio/all
    participant Auth as get_current_user<br/>(Dependency)
    participant PortfolioService as portfolio_service<br/>(Python Service)
    participant CompositePortfolio as CompositePortfolio<br/>(wpmv2)
    participant PriceService as PriceService<br/>(wpmv2)
    participant State as app.state

    User->>UI: Navigate to /portfolio
    UI->>Hook: Component mounts, calls usePortfolio()
    Hook->>Service: getAllPositions(page, size, sort_by, sort_order)
    Service->>API: GET /portfolio/all?page=1&size=50&sort_by=ticker
    API->>Route: HTTP Request + JWT Token in Header
    Route->>Auth: Validate JWT token
    Auth-->>Route: Username (if valid)
    Route->>State: Retrieve composite_portfolio
    State-->>Route: CompositePortfolio instance
    Route->>State: Retrieve price_service
    State-->>Route: PriceService instance
    Route->>PortfolioService: get_all_positions(composite, price_service, sort_by, sort_order)
    PortfolioService->>CompositePortfolio: get_positions_with_allocations()
    CompositePortfolio->>PriceService: fetch_price_map(composite, price_service)
    PriceService-->>CompositePortfolio: Dict[Asset, Optional[float]]
    CompositePortfolio-->>PortfolioService: Positions with allocations
    PortfolioService->>CompositePortfolio: get_total_cost_basis()<br/>get_total_market_value()<br/>get_total_unrealized_pnl()<br/>get_total_realized_pnl()
    PortfolioService-->>Route: List[Position] + Totals
    Route->>PortfolioService: Apply pagination
    PortfolioService-->>Route: Paginated result
    Route-->>API: JSON Response (PortfolioAllResponse)
    API-->>Service: Typed Response
    Service-->>Hook: PortfolioAllResponse
    Hook->>Hook: Update React state
    Hook-->>UI: positions, totals, loading, error
    UI-->>User: Render table with positions
```

### 4.2 Component Architecture

The system follows a layered architecture on both frontend and backend:

**Frontend Layers**:
- **Pages**: UI components that compose smaller components (`PortfolioOverview.tsx`)
- **Hooks**: Custom React hooks managing data fetching and state (`usePortfolio.ts`)
- **Services**: API service wrappers providing typed interfaces (`portfolioService.ts`)
- **API Client**: Generated TypeScript client from OpenAPI spec (`src/api/client/`)

**Backend Layers**:
- **Routes**: FastAPI route handlers defining endpoints (`wpm_backend/api/routes.py`)
- **Dependencies**: FastAPI dependency injection for authentication, state access (`get_current_user`, `get_composite_portfolio`)
- **Services**: Business logic layer that orchestrates wpmv2 library calls (`wpm_backend/services/portfolio_service.py`)
- **wpm Library**: Domain layer providing core portfolio functionality

**State Management**:
- **Frontend**: React state managed via hooks (`useState`, `useEffect`) and context (`AuthContext`)
- **Backend**: Application state stored in `app.state` (FastAPI application state):
  - `app.state.composite_portfolio`: CompositePortfolio loaded at startup
  - `app.state.price_service`: PriceService instance
  - `app.state.asset_service`: AssetService instance
  - `app.state.performance_cache`: Pre-calculated performance history

```mermaid
graph TB
    subgraph Frontend_Layers["Frontend Architecture"]
        Page[Pages<br/>PortfolioOverview.tsx]
        Hook[Custom Hooks<br/>usePortfolio.ts]
        Service[Service Layer<br/>portfolioService.ts]
        Client[Generated API Client<br/>DefaultService]
    end
    
    subgraph Backend_Layers["Backend Architecture"]
        Route[Route Handlers<br/>routes.py]
        Dep[FastAPI Dependencies<br/>get_current_user<br/>get_composite_portfolio]
        ServicePy[Service Layer<br/>portfolio_service.py]
        WPM[wpmv2 Library<br/>CompositePortfolio<br/>PriceService]
    end
    
    Page --> Hook
    Hook --> Service
    Service --> Client
    Client -->|HTTP REST| Route
    Route --> Dep
    Route --> ServicePy
    ServicePy --> WPM
```

## 5. Security Design

### 5.1 Authentication Flow

The system uses JWT (JSON Web Token) based authentication:

**Login Process**:

1. **User Login**: Frontend sends POST `/login` with username/password
2. **Credential Validation**: Backend validates against static credentials from `.env` file
3. **Token Generation**: Backend generates JWT token using HS256 algorithm
   - Token payload includes: `sub` (username), `exp` (expiry), `iat` (issued at)
   - Default expiry: 1 hour (60 minutes)
4. **Token Storage**: Frontend stores token in `localStorage` and `OpenAPI.TOKEN` configuration

**Authentication Sequence**:
```mermaid
sequenceDiagram
    participant User
    participant LoginPage as Login Page
    participant AuthService as authService
    participant Backend as /login endpoint
    participant AuthModule as auth.py
    participant Settings as Settings (.env)
    participant Storage as localStorage

    User->>LoginPage: Enter username/password
    LoginPage->>AuthService: login(username, password)
    AuthService->>Backend: POST /login {username, password}
    Backend->>AuthModule: authenticate_user(username, password, settings)
    AuthModule->>Settings: Validate credentials
    Settings-->>AuthModule: Valid/Invalid
    alt Valid Credentials
        AuthModule->>AuthModule: create_access_token(data, settings)
        AuthModule-->>Backend: JWT Token
        Backend-->>AuthService: {access_token, token_type: "bearer"}
        AuthService->>Storage: Store token in localStorage
        AuthService->>AuthService: Set OpenAPI.TOKEN
        AuthService-->>LoginPage: Success
        LoginPage->>LoginPage: Navigate to /portfolio
    else Invalid Credentials
        Backend-->>AuthService: 401 Unauthorized
        AuthService-->>LoginPage: Error message
    end
```

### 5.2 Protected Routes

**Backend Protection**:
- All endpoints except `/login` require JWT authentication
- `get_current_user` dependency extracts token from `Authorization: Bearer <token>` header
- Token verification validates signature and expiry
- Unauthorized requests (401) return standard error response

**Frontend Protection**:
- `ProtectedRoute` wrapper component checks `isAuthenticated` from `AuthContext`
- Unauthenticated users are redirected to `/login`
- 401 responses from API trigger automatic logout and redirect

**Protected Route Access**:
```mermaid
sequenceDiagram
    participant User
    participant Route as ProtectedRoute
    participant AuthContext as AuthContext
    participant API as API Request
    participant Backend as Protected Endpoint
    participant Auth as get_current_user

    User->>Route: Navigate to /portfolio
    Route->>AuthContext: Check isAuthenticated
    alt Authenticated
        AuthContext-->>Route: true
        Route->>Route: Render component
        Route->>API: API request with JWT token
        API->>Backend: GET /portfolio/all + Authorization header
        Backend->>Auth: Extract and verify token
        Auth-->>Backend: Username (if valid)
        Backend-->>API: 200 OK + Data
        API-->>Route: Success response
    else Not Authenticated
        AuthContext-->>Route: false
        Route->>Route: Redirect to /login
    else Token Expired (401)
        Backend-->>API: 401 Unauthorized
        API->>AuthContext: Clear token
        AuthContext->>Route: Redirect to /login
    end
```

### 5.3 Security Configuration

**JWT Configuration** (Backend):
- **Algorithm**: HS256 (HMAC with SHA-256)
- **Secret Key**: Stored in `.env` file (`SECRET_KEY`), minimum 32 characters recommended
- **Token Expiry**: Configurable via `ACCESS_TOKEN_EXPIRE_MINUTES` (default: 60 minutes)
- **Token Storage**: Frontend stores in `localStorage` (consider httpOnly cookies for production)

**Credential Management**:
- Username/password stored in `.env` file as plain text (static authentication)
- `.env` file should never be committed to version control (gitignored)
- Future enhancements may include password hashing and database-backed user management

### 5.4 Security References

- **Backend Authentication**: See `wpm-backend/SPEC/spec.md` sections:
  - `wpm_backend/auth/auth.py`: Authentication logic and token generation
  - `wpm_backend/api/routes.py`: Protected endpoint definitions
- **Frontend Authentication**: See `wpm-web/SPEC/ui/login.md` and `wpm-web/src/routes.tsx` for route protection

## 6. Data Retrieval and Persistence Lifecycle

### 6.1 Data Types

The system handles several types of data:

1. **Portfolio Trade Data**: CSV files containing trade history (buys/sells) from multiple brokers
2. **Financial Market Data**: Real-time and historical asset prices from external APIs (Yahoo Finance, CoinGecko)
3. **Asset Metadata**: Asset information (name, sector, industry, market cap, etc.)
4. **Performance History**: Pre-calculated portfolio value over time

### 6.2 Data Entry Points

**Trade Data Entry**:
- **Source**: CSV files in `wpm-backend/import/` directory
- **Process**: Imported at backend startup via `wpm.importer.import_csv_files(import_dir)`
- **Format**: CSV files with columns: Date, Ticker, Action, Quantity, Price, Broker, etc.
- **Timing**: Import happens once at application startup
- **Refresh**: Requires backend restart after CSV file updates

**Financial Data Entry**:
- **Source**: External APIs (Yahoo Finance for stocks/ETFs, CoinGecko for crypto)
- **Process**: Fetched on-demand via `PriceService.get_price()` or `fetch_price_map()`
- **Trigger**: Price requests triggered by:
  - Portfolio positions endpoint (needs current prices for market values)
  - Asset lots endpoint (needs current prices for unrealized P&L)
  - Performance calculations (needs historical prices)
- **Refresh**: Automatic based on cache expiry (10 minutes) or on-demand

**Metadata Entry**:
- **Source**: External APIs via `AssetService`
- **Process**: Fetched on-demand via `AssetService.get_metadata()` or batch via `get_metadata_batch()`
- **Trigger**: Metadata requests triggered by frontend asset metadata endpoints
- **Refresh**: Cached indefinitely within AssetService, refreshed on cache miss

### 6.3 Data Storage

**In-Memory Runtime Storage (Backend Application State)**:

| State Variable | Type | Purpose | Lifecycle |
|----------------|------|---------|-----------|
| `app.state.composite_portfolio` | `CompositePortfolio` | Main portfolio loaded from CSV | Created at startup, persists until restart |
| `app.state.historical_portfolio` | `CompositePortfolio` | Cloned portfolio for performance calculations | Created at startup from composite_portfolio clone |
| `app.state.performance_cache` | `Dict[str, PortfolioHistoryPoint]` | Pre-calculated performance history points keyed by date | Created at startup, cached until restart |
| `app.state.performance_cache_end_date` | `Optional[date]` | Maximum date in performance cache | Set to `date.today()` at startup |
| `app.state.price_service` | `PriceService` | Price fetching service with internal caches | Created at startup, persists until restart |
| `app.state.asset_service` | `AssetService` | Asset metadata service with internal cache | Created at startup, persists until restart |

**Persistent Cache Storage (wpmv2 Library)**:

All caches stored in `~/.wpm/` directory (user home directory):

| Cache File | Purpose | Validity | Location |
|------------|---------|----------|----------|
| `price_cache.parquet` | Current asset prices | 10 minutes | `~/.wpm/price_cache.parquet` |
| `historical_price_cache.parquet` | Historical asset prices | Indefinite | `~/.wpm/historical_price_cache.parquet` |
| `currency_cache.parquet` | Currency exchange rates | 24 hours (1440 minutes) | `~/.wpm/currency_cache.parquet` |
| `asset_metadata_cache.parquet` | Asset metadata | Indefinite | `~/.wpm/asset_metadata_cache.parquet` |

**Frontend Storage**:
- **JWT Token**: `localStorage.getItem('TOKEN_KEY')` and `localStorage.getItem('USER_KEY')`
- **Portfolio Data**: No persistent storage - fetched on-demand from backend

### 6.4 Caching Strategy

**Price Caching**:
- **Layer 1**: LRU in-memory cache in `PriceService` instance
- **Layer 2**: Parquet file cache on disk (`~/.wpm/price_cache.parquet`)
- **Validity**: 10 minutes (cache considered stale after 10 minutes)
- **Refresh**: On cache miss or expiry, fetches from external API

**Performance Caching**:
- **Strategy**: Pre-calculated at startup from portfolio `start_date` to `date.today()`
- **Storage**: In-memory dictionary keyed by ISO date string (YYYY-MM-DD)
- **Calculation**: Uses `wpm.portfolio.get_historical_performance()` at startup
- **Limitation**: Cache only valid up to `cache_end_date` (startup date); requests for dates after require new calculation (currently returns error)

**Metadata Caching**:
- **Strategy**: AssetService maintains internal cache with parquet file persistence
- **Retrieval**: Batch retrieval for efficiency (`get_metadata_batch()`)
- **Persistence**: Cached in `~/.wpm/asset_metadata_cache.parquet`

**Position Calculation Caching**:
- **Strategy**: LRU cache in wpm library for FIFO position calculations
- **Cache Key**: Based on trades list, asset type filter, ticker filter
- **Size**: Maximum 128 entries (`maxsize=128`)
- **Purpose**: Avoid recalculation of positions when trade data hasn't changed

### 6.5 Refresh Mechanisms

**Trade Data Refresh**:
- Requires backend restart after CSV file updates
- New CSV files placed in `import/` directory are processed on next startup
- No hot-reload mechanism (by design for data consistency)

**Price Data Refresh**:
- **Automatic**: Refreshed when cache expires (10 minutes) or on cache miss
- **On-Demand**: Can be triggered by clearing cache files manually
- **Cache Staleness**: Stale cache may be used if API fetch fails (fallback behavior)

**Performance Cache Refresh**:
- Calculated once at backend startup
- Endpoint validates that `end_date <= cache_end_date`
- Requests beyond cache date return 400 error (indicates max available date)
- Full refresh requires backend restart

**Metadata Refresh**:
- Cached indefinitely within AssetService
- Refreshed automatically on cache miss
- Manual refresh: Clear `~/.wpm/asset_metadata_cache.parquet` file

### 6.6 Data Lifecycle Diagram

```mermaid
flowchart TB
    Start([Backend Startup]) --> CSV[Read CSV Files<br/>from import/]
    CSV --> Import[wpm.importer<br/>import_csv_files]
    Import --> Composite[Create CompositePortfolio<br/>app.state.composite_portfolio]
    Composite --> Clone[Clone Portfolio<br/>app.state.historical_portfolio]
    Clone --> PerfCache[Calculate Performance Cache<br/>wpm.portfolio.get_historical_performance]
    PerfCache --> StoreCache[Store in<br/>app.state.performance_cache]
    
    API_Request([API Request for Prices]) --> CheckCache{Cache<br/>Valid?}
    CheckCache -->|Yes| ReturnCache[Return Cached Price]
    CheckCache -->|No| FetchAPI[Fetch from External API<br/>Yahoo Finance / CoinGecko]
    FetchAPI --> UpdateCache[Update Cache<br/>~/.wpm/price_cache.parquet]
    UpdateCache --> ReturnPrice[Return Price]
    
    API_Perf([API Request for Performance]) --> CheckPerfCache{Cache<br/>Available?}
    CheckPerfCache -->|Yes| FilterCache[Filter by Date Range<br/>Apply Granularity]
    CheckPerfCache -->|No| Error[Return 500 Error]
    FilterCache --> ReturnPerf[Return History Points]
    
    style Start fill:#e1f5ff
    style Composite fill:#fff4e1
    style StoreCache fill:#e8f5e9
    style ReturnCache fill:#f3e5f5
    style ReturnPrice fill:#f3e5f5
    style ReturnPerf fill:#f3e5f5
```

## 7. Configuration

Configuration is managed at three levels: backend, frontend, and domain library. Each project has its own configuration file(s) and loading mechanisms.

### 7.1 Backend Configuration

**Location**: `.env` file in `wpm-backend/` directory (gitignored)

**Configuration Class**: `wpm_backend/config.py` - `Settings` class (Pydantic `BaseSettings`)

**Key Parameters**:

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `username` | str | Yes | - | Authentication username |
| `password` | str | Yes | - | Authentication password |
| `secret_key` | str | Yes | - | JWT signing key (min 32 chars recommended) |
| `algorithm` | str | No | `"HS256"` | JWT algorithm |
| `access_token_expire_minutes` | int | No | `60` | JWT token expiry in minutes |
| `import_dir` | str | No | `"import"` | CSV import directory path |
| `log_level` | str | No | `"INFO"` | Logging level (DEBUG, INFO, WARNING, ERROR) |
| `log_dir` | str | No | `"logs"` | Log directory path |
| `enable_performance_cache` | bool | No | `True` | Enable/disable performance cache pre-calculation |

**Loading Mechanism**: `.env` file loaded via `python-dotenv` in `config.py` using `load_dotenv()`

**Usage**: Settings accessed via `get_settings()` function throughout backend code

**Example `.env` file**:
```
USERNAME=admin
PASSWORD=secretpassword
SECRET_KEY=your-secret-key-minimum-32-characters-long
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
IMPORT_DIR=import
LOG_LEVEL=INFO
LOG_DIR=logs
ENABLE_PERFORMANCE_CACHE=true
```

### 7.2 Frontend Configuration

**Location**: `.env.local` file in `wpm-web/` directory or environment variables (Vite uses `VITE_` prefix)

**Configuration File**: `wpm-web/src/api/config.ts`

**Key Parameters**:

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `VITE_API_BASE_URL` | string | No | `"http://localhost:8000"` | Backend API base URL |
| `VITE_USE_MOCK` | string | No | `"false"` | Enable mock mode (set to `"true"` to use MSW) |

**Loading Mechanism**: Environment variables accessed via `import.meta.env.VITE_API_BASE_URL` (Vite's environment variable syntax)

**Usage**: 
- `OpenAPI.BASE` configured from `VITE_API_BASE_URL`
- `apiClient.baseURL` set from `VITE_API_BASE_URL`
- Mock mode determined by `VITE_USE_MOCK === "true"`

**Example `.env.local` file**:
```
VITE_API_BASE_URL=http://localhost:8000
VITE_USE_MOCK=false
```

### 7.3 wpmv2 Configuration

**Location**: `.env` file in `wpmv2/` directory (optional)

**Configuration Class**: `wpmv2/src/wpm/config.py` - `Config` class

**Key Parameters**:

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `COINGECKO_API_KEY` | str | No | `None` | Optional CoinGecko API key |
| `COINGECKO_API_IS_DEMO` | str | No | `"false"` | Demo mode flag (set to `"true"` or `"1"` or `"yes"`) |

**Storage Paths** (Class variables, not configurable):

| Path Variable | Default Value | Purpose |
|---------------|---------------|---------|
| `CACHE_DIR` | `Path.home() / ".wpm"` | Base directory for all cache files |
| `CACHE_FILE` | `CACHE_DIR / "price_cache.parquet"` | Current price cache |
| `HISTORICAL_CACHE_FILE` | `CACHE_DIR / "historical_price_cache.parquet"` | Historical price cache |
| `CURRENCY_CACHE_FILE` | `CACHE_DIR / "currency_cache.parquet"` | Currency exchange rate cache |
| `ASSET_METADATA_CACHE_FILE` | `CACHE_DIR / "asset_metadata_cache.parquet"` | Asset metadata cache |

**Cache Validity** (Class variables):

| Variable | Value | Purpose |
|----------|-------|---------|
| `CACHE_VALIDITY_MINUTES` | `10` | Price cache validity in minutes |
| `CURRENCY_CACHE_VALIDITY_MINUTES` | `1440` | Currency cache validity in minutes (24 hours) |

**Loading Mechanism**: Environment variables loaded via `os.getenv()` after `load_dotenv()` call

**Usage**: Configuration accessed via `Config.CACHE_DIR`, `Config.CACHE_FILE`, etc.

### 7.4 Configuration Summary Table

| Project | Configuration File | Loaded From | Access Method | Key Settings |
|---------|-------------------|-------------|---------------|--------------|
| **wpm-backend** | `.env` | `wpm-backend/.env` | `get_settings()` | Authentication, JWT, import directory, logging |
| **wpm-web** | `.env.local` | `wpm-web/.env.local` | `import.meta.env.VITE_*` | API base URL, mock mode |
| **wpmv2** | `.env` (optional) | `wpmv2/.env` | `Config` class variables | API keys, cache paths (hardcoded) |

## 8. Major User Functions

This section describes the major user-facing functions from a system implementation perspective, showing how each feature flows through the three-project architecture.

### 8.1 Portfolio Overview

**Purpose**: Display all portfolio positions in a sortable, paginated table with portfolio-level totals.

**Frontend Implementation**:
- **Component**: `wpm-web/src/pages/PortfolioOverview/PortfolioOverview.tsx`
- **Hook**: `wpm-web/src/hooks/usePortfolio.ts`
- **Service**: `wpm-web/src/api/services/portfolioService.ts`
- **Route**: `/portfolio` (protected)

**Backend Implementation**:
- **Endpoint**: `GET /portfolio/all`
- **Route Handler**: `wpm_backend/api/routes.py` - `get_all_positions_endpoint()`
- **Service**: `wpm_backend/services/portfolio_service.py` - `get_all_positions()`
- **Models**: `wpm_backend/models/portfolio.py` - `PortfolioAllResponse`, `Position`

**Data Flow**:
1. User navigates to `/portfolio` route
2. `ProtectedRoute` checks authentication via `AuthContext`
3. `PortfolioOverview` component mounts and calls `usePortfolio()` hook with pagination/sort parameters
4. Hook calls `portfolioService.getAllPositions(params)` 
5. Generated API client sends `GET /portfolio/all?page=1&size=50&sort_by=ticker&sort_order=asc` with JWT token
6. Backend route handler validates JWT via `get_current_user` dependency
7. Route handler retrieves `composite_portfolio` and `price_service` from `app.state`
8. Service layer calls:
   - `wpm.portfolio.get_positions_with_allocations(composite_portfolio, price_map)`
   - `composite_portfolio.get_total_cost_basis()`
   - `composite_portfolio.get_total_market_value(price_map)`
   - `composite_portfolio.get_total_unrealized_pnl(price_map)`
   - `composite_portfolio.get_total_realized_pnl()`
9. Prices fetched via `PriceService.fetch_price_map()` (uses cache or external API)
10. Positions transformed to API `Position` models (Pydantic)
11. Pagination applied via `fastapi-pagination`
12. Response returned as `PortfolioAllResponse` JSON
13. Frontend hook updates React state
14. Component renders Material UI table with sortable columns and pagination controls

**Key Features**:
- Server-side sorting by any column (ticker, asset_type, quantity, prices, values, gains/losses)
- Server-side pagination with configurable page size (10, 20, 50, 100)
- Real-time price fetching (cached with 10-minute validity)
- Portfolio totals calculated across all positions (not just current page)
- Allocation percentages calculated dynamically

**Related Endpoints**:
- `GET /asset/metadata/all`: Fetches metadata for all tickers (non-blocking, triggered after positions load)

### 8.2 Asset Lots and Trades

**Purpose**: Display detailed lot tracking and trade history for individual assets with broker breakdown and P&L calculations.

#### 8.2.1 Asset Lots View

**Frontend Implementation**:
- **Component**: `wpm-web/src/pages/AssetLots/AssetLots.tsx`
- **Hook**: `wpm-web/src/hooks/useAssetLots.ts` (or similar)
- **Service**: `wpm-web/src/api/services/portfolioService.ts` - `getAssetLots()`
- **Route**: `/portfolio/lots/:ticker` (protected)

**Backend Implementation**:
- **Endpoint**: `GET /portfolio/lots/{ticker}`
- **Route Handler**: `wpm_backend/api/routes.py` - `get_asset_lots_endpoint()`
- **Service**: `wpm_backend/services/portfolio_service.py` - `get_asset_lots()`, `get_asset_positions_by_broker()`
- **Models**: `wpm_backend/models/portfolio.py` - `PortfolioAssetLotsResponse`, `Lot`, `OverallPosition`, `BrokerPosition`

**Data Flow**:
1. User navigates from portfolio overview (clicking on asset) or directly to `/portfolio/lots/{ticker}`
2. Frontend extracts ticker from route parameters
3. Service calls `GET /portfolio/lots/{ticker}?page=1&size=20&brokers=IBKR,Futu&start_date=2024-01-01` (filters optional)
4. Backend route handler validates JWT and retrieves `composite_portfolio` and `price_service`
5. Service layer calls:
   - `composite_portfolio.get_asset_lots(ticker, start_date, end_date, brokers, prices=price_map)`
   - `composite_portfolio.get_asset_positions_by_broker(ticker)` for broker breakdown
6. For each lot, calculates:
   - `lot.get_realized_pnl()` (no parameters)
   - `lot.get_unrealized_pnl(current_price)` (from price_map)
   - `lot.get_total_pnl(current_price)`
7. Response includes:
   - Paginated list of `Lot` objects with P&L breakdown
   - `OverallPosition` aggregated across all/filtered brokers
   - `List[BrokerPosition]` showing per-broker positions
8. Frontend displays lots table with filters for date range and brokers

**Key Features**:
- FIFO lot tracking with remaining quantity
- Realized P&L from matched sells
- Unrealized P&L on remaining quantity
- Broker-level position breakdown
- Date range filtering (inclusive)
- Broker filtering (comma-separated list)
- Pagination and sorting

#### 8.2.2 Asset Trades View

**Frontend Implementation**:
- **Component**: `wpm-web/src/pages/AssetTrades/AssetTrades.tsx`
- **Service**: `wpm-web/src/api/services/portfolioService.ts` - `getAssetTrades()`
- **Route**: `/portfolio/trades/:ticker` (protected)

**Backend Implementation**:
- **Endpoint**: `GET /portfolio/trades/{ticker}`
- **Route Handler**: `wpm_backend/api/routes.py` - `get_asset_trades_endpoint()`
- **Service**: `wpm_backend/services/portfolio_service.py` - `get_asset_trades()`
- **Models**: `wpm_backend/models/portfolio.py` - `PortfolioAssetTradesResponse`, `Trade`

**Data Flow**:
1. User navigates to `/portfolio/trades/{ticker}`
2. Frontend calls `GET /portfolio/trades/{ticker}?page=1&size=20&start_date=2024-01-01&sort_by=date&sort_order=desc`
3. Backend route handler validates JWT and retrieves `composite_portfolio`
4. Service layer calls `composite_portfolio.get_asset_trades(ticker)` with optional date filtering
5. Trades filtered by date range (if provided) and sorted
6. Response includes paginated list of `Trade` objects
7. Frontend displays trade history table with date, action (Buy/Sell), quantity, price, broker

**Key Features**:
- Complete trade history for asset
- Date range filtering
- Sorting by date, quantity, price, etc.
- Pagination

### 8.3 Portfolio Performance Visualization

**Purpose**: Display time-series chart of portfolio value over time with configurable granularity.

**Frontend Implementation**:
- **Component**: `wpm-web/src/pages/PortfolioPerformance/PortfolioPerformance.tsx`
- **Hook**: `wpm-web/src/hooks/usePortfolioPerformance.ts`
- **Service**: `wpm-web/src/api/services/portfolioService.ts` - `getPortfolioPerformance()`
- **Chart Library**: Recharts (React charting library)
- **Route**: `/portfolio/performance` (protected)

**Backend Implementation**:
- **Endpoint**: `GET /portfolio/all/performance`
- **Route Handler**: `wpm_backend/api/routes.py` - `get_portfolio_performance_endpoint()`
- **Service**: `wpm_backend/services/portfolio_service.py` - `get_cached_portfolio_performance()`, `apply_granularity_filter()`
- **Models**: `wpm_backend/models/portfolio.py` - `PortfolioPerformanceResponse`, `PortfolioHistoryPoint`

**Data Flow**:
1. User navigates to `/portfolio/performance`
2. Frontend hook calls service with date range and granularity parameters:
   - `start_date`: Optional, defaults to portfolio start date
   - `end_date`: Optional, defaults to today
   - `granularity`: "daily" (default), "weekly", or "monthly"
3. API request: `GET /portfolio/all/performance?start_date=2024-01-01&end_date=2024-12-31&granularity=weekly`
4. Backend route handler:
   - Retrieves `performance_cache` and `cache_end_date` from `app.state` via dependency
   - Retrieves `historical_portfolio` from `app.state`
   - Validates `end_date <= cache_end_date` (returns 400 if exceeded)
   - Parses and validates date range
5. Service layer:
   - Calls `get_cached_portfolio_performance()` to retrieve history points from cache for date range
   - Calls `apply_granularity_filter()` to filter points based on granularity:
     - "daily": Returns all points
     - "weekly": Returns points at weekly intervals (Mondays)
     - "monthly": Returns points at start of each month
6. Response contains `List[PortfolioHistoryPoint]` with:
   - `date`: ISO date string
   - `total_market_value`: Portfolio value on that date
   - `asset_positions`: Dict mapping ticker to position value
   - `prices`: Dict mapping ticker to price
7. Frontend renders time-series chart using Recharts showing portfolio value over time
8. User can select date range presets: "portfolio_start", "ytd", "52w"

**Performance Cache Details**:
- **Pre-calculation**: Calculated at backend startup using `wpm.portfolio.get_historical_performance()`
- **Range**: From portfolio `start_date` to `date.today()` (startup date)
- **Storage**: In-memory dictionary (`app.state.performance_cache`) keyed by ISO date string
- **Limitation**: Cache only valid up to `cache_end_date`; requests beyond require backend restart for recalculation
- **Refresh**: Requires backend restart to recalculate cache

**Key Features**:
- Pre-calculated cache for fast response times
- Granularity filtering (daily/weekly/monthly) applied on-demand
- Date range selection with presets
- Time-series visualization with Recharts
- Asset-level position breakdown in history points

**Performance Optimization**:
- History points calculated once at startup (may take time for large portfolios)
- Cache lookups are O(1) dictionary access
- Granularity filtering applied in-memory (no re-fetching)

## 9. References to Project Documentation

For detailed implementation specifications and module documentation, refer to:

### wpm-web Documentation
- **Main Specification**: `wpm-web/SPEC/spec.md` - Complete frontend specification
- **UI Specifications**: `wpm-web/SPEC/ui/` - Detailed UI component specifications:
  - `login.md`: Login page specification
  - `portfolio-overview.md`: Portfolio overview page specification
  - Other UI specifications as needed

### wpm-backend Documentation
- **Main Specification**: `wpm-backend/SPEC/spec.md` - Complete backend API specification including:
  - Module requirements and responsibilities
  - API endpoint definitions
  - Data models (Pydantic)
  - External dependencies
  - Testing requirements
  - Security considerations

### wpmv2 Documentation
- **Module Specifications**: `wpmv2/SPEC/modules.md` - Domain module documentation
- **Data Models**: `wpmv2/SPEC/data-models.md` - Domain model specifications
- **API Documentation**: `wpmv2/src/wpm/docs/api.md` - Library API reference (in installed package)

## Appendix: Key File References

### Backend Key Files
- `wpm-backend/wpm_backend/main.py`: FastAPI application entry point
- `wpm-backend/wpm_backend/config.py`: Configuration management
- `wpm-backend/wpm_backend/auth/auth.py`: Authentication logic
- `wpm-backend/wpm_backend/api/routes.py`: API route definitions
- `wpm-backend/wpm_backend/services/portfolio_service.py`: Portfolio business logic
- `wpm-backend/wpm_backend/utils/startup.py`: Startup logic (CSV import, cache initialization)

### Frontend Key Files
- `wpm-web/src/App.tsx`: Main app component with routing
- `wpm-web/src/routes.tsx`: Route definitions with protection
- `wpm-web/src/context/AuthProvider.tsx`: Authentication context provider
- `wpm-web/src/hooks/usePortfolio.ts`: Portfolio data fetching hook
- `wpm-web/src/api/config.ts`: API configuration

### Domain Library Key Files
- `wpmv2/src/wpm/importer.py`: CSV import functionality
- `wpmv2/src/wpm/portfolio.py`: Portfolio and position calculations
- `wpmv2/src/wpm/pricing/service.py`: Price fetching and caching
- `wpmv2/src/wpm/asset/service.py`: Asset metadata retrieval
