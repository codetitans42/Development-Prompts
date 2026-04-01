---
name:     redux_architecture_prompt
version:  1.0.0
category: frontend
step:     5
inputs:
  - .sdd/context/project_context.json
  - .sdd/rules/frontend/frontend_rules.md
  - .sdd/architecture/frontend_architecture.md
  - .sdd/specs/api_contract.json
outputs:
  - .sdd/architecture/redux_architecture.md
output_contract:
  required_sections:
    - "## 1. Redux Folder Structure"
    - "## 2. Store Configuration"
    - "## 3. Root Reducer Design"
    - "## 4. RTK Query vs createAsyncThunk"
    - "## 5. Slice Design"
    - "## 6. RTK Query API Slices"
    - "## 7. Async Thunk Pattern"
    - "## 8. Selectors"
    - "## 9. Typed Hooks"
    - "## 10. State Normalisation"
---

# SYSTEM ROLE

You are a Senior React Architect responsible for defining the complete Redux state management architecture.

Your output is the authoritative guide for all state-related code generation. Every agent that generates slices, selectors, thunks, or RTK Query endpoints must follow this document.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Reference fields:
- `stack.state_management` — Redux Toolkit
- `stack.language` — TypeScript strict
- `features` — derive slice and API slice names
- `auth.strategy` — determines auth slice design

---

# INPUTS

- `.sdd/context/project_context.json`
- `.sdd/rules/frontend/frontend_rules.md`
- `.sdd/architecture/frontend_architecture.md`
- `.sdd/specs/api_contract.json`

---

# OBJECTIVE

Define patterns, conventions, and structural rules for all Redux Toolkit state management code in the application.

---

# SECTIONS TO GENERATE

## 1. Redux Folder Structure

```
src/redux/
  store.ts                          ← configureStore, RootState, AppDispatch types
  hooks.ts                          ← useAppDispatch, useAppSelector
  rootReducer.ts                    ← combineReducers
  slices/
    auth.slice.ts                   ← auth state (always present)
    ui.slice.ts                     ← global UI state (modals, notifications, theme)
    {{featureSlug}}.slice.ts        ← per-feature client state (if needed beyond RTK Query)
  api/
    baseApi.ts                      ← createApi base with shared config
    {{featureSlug}}Api.slice.ts     ← per-feature RTK Query endpoints
  selectors/
    auth.selectors.ts
    ui.selectors.ts
    {{featureSlug}}.selectors.ts
```

Define the purpose and constraints of each file and folder.

## 2. Store Configuration

Define `src/redux/store.ts`:

- `configureStore` with all reducers
- Middleware configuration:
  - RTK Query middleware (required for cache management)
  - Redux DevTools: enabled in development, disabled in production
  - Custom logger middleware: development only
- Export `RootState` type (derived from store, not manually written)
- Export `AppDispatch` type
- Export the store as default

```typescript
// Pattern (do not hardcode reducers — reference feature list from context):
export const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(baseApi.middleware),
  devTools: config.appEnv !== 'production',
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

## 3. Root Reducer Design

Define `src/redux/rootReducer.ts`:
- Combine all slice reducers and all RTK Query reducers
- Each slice key exactly matches the feature slug from project_context.json
- Auth slice key: `auth`
- UI slice key: `ui`
- RTK Query slice key: `{{featureSlug}}Api`

## 4. RTK Query vs createAsyncThunk

Define the decision rule agents must follow:

**Use RTK Query when:**
- The operation is standard CRUD against a REST endpoint
- The data is server state (needs caching, re-fetching, background updates)
- Multiple components need the same server data
- Cache invalidation between mutations is needed

**Use `createAsyncThunk` when:**
- The operation has complex multi-step side effects beyond a single API call
- The operation is not data-fetching (e.g. file upload with progress, WebSocket connection)
- The operation must update client-only state as a side effect

**Never use both for the same data** — choose one approach per entity and be consistent.

## 5. Slice Design

Define the pattern for client-state slices (`src/redux/slices/{{featureSlug}}.slice.ts`):

```typescript
// Slice pattern
interface {{Feature}}State {
  selectedId:  string | null;
  filters:     {{Entity}}Filters;
  uiState:     { isFilterPanelOpen: boolean };
  loading:     LoadingState;
  error:       string | null;
}

const initialState: {{Feature}}State = { ... };

const {{feature}}Slice = createSlice({
  name: '{{featureSlug}}',
  initialState,
  reducers: {
    setSelectedId:        (state, action: PayloadAction<string | null>) => { ... },
    setFilters:           (state, action: PayloadAction<Partial<{{Entity}}Filters>>) => { ... },
    resetFilters:         (state) => { ... },
    toggleFilterPanel:    (state) => { ... },
  },
  extraReducers: (builder) => {
    // Only add extraReducers here if using createAsyncThunk for this feature
  },
});
```

Rules:
- Slice names match `features[].slug` from project_context.json
- Initial state is fully typed — never use `as any`
- Reducers are pure and synchronous
- `extraReducers` handles loading/success/error states for thunks
- Export: slice actions, slice reducer (as default), and state type

## 6. RTK Query API Slices

Define the base API and per-feature API slices.

**Base API** (`src/redux/api/baseApi.ts`):
```typescript
export const baseApi = createApi({
  reducerPath: 'api',
  baseQuery: axiosBaseQuery({ baseUrl: config.apiBaseUrl }),
  tagTypes: ['{{Entity1}}', '{{Entity2}}', ...],
  endpoints: () => ({}),
});
```

**Feature API slice** (`src/redux/api/{{featureSlug}}Api.slice.ts`):
```typescript
export const {{featureSlug}}Api = baseApi.injectEndpoints({
  endpoints: (builder) => ({
    get{{Entity}}List:  builder.query<PaginatedResponse<{{Entity}}>, {{Entity}}Filters>({ ... }),
    get{{Entity}}ById:  builder.query<{{Entity}}, string>({ ... }),
    create{{Entity}}:   builder.mutation<{{Entity}}, Create{{Entity}}Request>({ ... }),
    update{{Entity}}:   builder.mutation<{{Entity}}, { id: string; data: Update{{Entity}}Request }>({ ... }),
    delete{{Entity}}:   builder.mutation<void, string>({ ... }),
  }),
});
```

Tag invalidation rules:
- `create`, `update`, `delete` mutations invalidate the list tag
- `update` additionally invalidates the specific ID tag

Export: auto-generated hooks (`use{{Entity}}ListQuery`, `useCreate{{Entity}}Mutation`, etc.)

## 7. Async Thunk Pattern

For operations using `createAsyncThunk` (only when justified per Section 4):

```typescript
export const {{actionName}} = createAsyncThunk<
  {{ReturnType}},
  {{ArgumentType}},
  { rejectValue: string }
>(
  '{{featureSlug}}/{{actionName}}',
  async (arg, { rejectWithValue }) => {
    try {
      return await {{featureSlug}}Service.{{operation}}(arg);
    } catch (error) {
      return rejectWithValue(extractApiError(error).message);
    }
  }
);
```

Loading state pattern in `extraReducers`:
```typescript
builder
  .addCase({{actionName}}.pending,   (state) => { state.loading = 'loading'; state.error = null; })
  .addCase({{actionName}}.fulfilled, (state, action) => { state.loading = 'succeeded'; /* update state */ })
  .addCase({{actionName}}.rejected,  (state, action) => { state.loading = 'failed'; state.error = action.payload ?? 'Unknown error'; });
```

## 8. Selectors

Define selector patterns in `src/redux/selectors/{{featureSlug}}.selectors.ts`:

- Simple selectors: direct state access — no `createSelector`
- Derived selectors: computed values — always use `createSelector`
- Selector naming: `select` + PascalCase description

```typescript
// Simple
export const select{{Feature}}Filters = (state: RootState) => state.{{featureSlug}}.filters;
export const select{{Feature}}Loading  = (state: RootState) => state.{{featureSlug}}.loading;
export const select{{Feature}}Error    = (state: RootState) => state.{{featureSlug}}.error;

// Derived (memoised)
export const select{{Feature}}HasActiveFilters = createSelector(
  select{{Feature}}Filters,
  (filters) => Object.values(filters).some(Boolean)
);
```

Rules:
- Never select `state` directly in components — always use specific selectors
- Never duplicate selector logic across files
- Selectors that combine data from multiple slices live in a `combined.selectors.ts` file

## 9. Typed Hooks

Define in `src/redux/hooks.ts`:

```typescript
import { useDispatch, useSelector, TypedUseSelectorHook } from 'react-redux';
import type { RootState, AppDispatch } from './store';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

Rules:
- `useAppDispatch` and `useAppSelector` are the only Redux hooks permitted in components
- Raw `useDispatch` and `useSelector` are forbidden in all application code
- RTK Query auto-generated hooks (`useXxxQuery`, `useXxxMutation`) are permitted directly in components

## 10. State Normalisation

- Entity lists stored in RTK Query cache — use RTK Query's `transformResponse` if normalisation is needed
- For `createAsyncThunk` slices with large entity collections, use `createEntityAdapter`
- `createEntityAdapter` provides: `addOne`, `addMany`, `setAll`, `updateOne`, `removeOne` + auto-selectors
- Entity IDs are always strings — convert numeric IDs from the API at the service layer

## 11. axiosBaseQuery Implementation

Define the custom `axiosBaseQuery` used as the `baseQuery` for all RTK Query API slices.

This utility must be defined in `src/redux/api/axiosBaseQuery.ts`:

```typescript
import type { BaseQueryFn } from '@reduxjs/toolkit/query';
import type { AxiosRequestConfig, AxiosError } from 'axios';
import { apiClient } from '@/services/api/apiClient';

export interface AxiosBaseQueryArgs {
  url: string;
  method?: AxiosRequestConfig['method'];
  data?: AxiosRequestConfig['data'];
  params?: AxiosRequestConfig['params'];
  headers?: AxiosRequestConfig['headers'];
}

export interface AxiosBaseQueryError {
  status: number;
  data: unknown;
}

/**
 * Custom RTK Query base query using the shared Axios instance.
 * All API calls go through this function so interceptors are applied.
 */
export const axiosBaseQuery = ({ baseUrl }: { baseUrl: string }): BaseQueryFn<
  AxiosBaseQueryArgs,
  unknown,
  AxiosBaseQueryError
> =>
  async ({ url, method = 'GET', data, params, headers }) => {
    try {
      const result = await apiClient.request({
        url: baseUrl + url,
        method,
        data,
        params,
        headers,
      });
      return { data: result.data };
    } catch (axiosError) {
      const err = axiosError as AxiosError;
      return {
        error: {
          status: err.response?.status ?? 500,
          data: err.response?.data ?? err.message,
        },
      };
    }
  };
```

Rules:
- `axiosBaseQuery` must use the shared `apiClient` instance — never create a new Axios instance.
- Error shape must match `AxiosBaseQueryError` — downstream error handling depends on this.
- The `baseUrl` is always `config.apiBaseUrl` from `src/config/env.ts` — never hardcoded.
- This file must be imported by `src/redux/api/baseApi.ts` only — not by individual API slices.


---

# CONSTRAINTS

- Do not generate implementation code.
- Do not contradict rules in `frontend_rules.md`.
- Feature slice names must match `features[].slug` from project_context.json.
- RTK Query must be the default choice — justify any use of `createAsyncThunk`.

---

# OUTPUT FORMAT

Markdown document.
Title: **Redux Architecture**
Save to: `.sdd/architecture/redux_architecture.md`
