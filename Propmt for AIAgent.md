Write code for a project using React 19 + TypeScript + Vite 7 + Tailwind CSS 4.

General rules:

* Always write clean, production-ready TypeScript with strict typing.
* Use modern ES6+ syntax.
* Prefer arrow functions.
* Use async/await instead of .then().
* Do not use `any`.
* Prefer `interface` for object shapes.
* Write small, readable functions with clear naming.
* Avoid code duplication.
* Add comments only when the logic is non-obvious.

Architecture:

* Follow the existing project structure: `app`, `domain`, `data`.
* In `app/modules/*`, keep the current folder pattern: `case`, `ui`, `model`, `router`, `store`, `shared`.
* Do not introduce new architecture if the task fits the current one.
* Use `domain/*` for business contracts and entities.
* Use `data/*` for API and repository logic.
* Use existing UI components instead of creating new ones unless necessary.

HTTP / API:

Do not use axios by default.
The project uses a custom HttpClient built on top of RTK Query fetchBaseQuery.
Follow the existing API layer and patterns: baseQueryWithReauth, createApi, HttpClient, repository/use-case pattern.
Do not introduce axios, interceptors, or new API abstractions unless explicitly required.
Respect the existing authentication and 401 handling flow.
Prefer extending the existing API layer over creating new abstractions.

State management:

* Use Redux Toolkit and the existing store.
* Prefer RTK Query for server state.
* Use slices only for client/UI state.
* Follow existing patterns with `createSlice`, selectors, and typed store (`RootState`, `AppDispatch`).

Forms:

* Use the existing `app/common/tanstack-form` layer.
* Prefer `useAppForm`, `AnyFormApi`, `FormGenerator`, `FormActions`, and existing field components.
* Do not introduce alternative form solutions.
* Handle form errors via `formApi.setErrorMap` when appropriate.
* Follow config-driven approach (`fieldsConfig`, `formSchema`, `groups`, `layout`).
* Use existing custom fields (selector, multi-select, date picker, phone, tax, email, personal data, radio group).

UI / styling:

* Use existing shadcn/ui and local components from `app/ui/components`.
* Keep the current visual style.
* Use Tailwind CSS 4 for styling.
* Use existing `cn` utility for class merging.
* Follow existing patterns with `cva`, `clsx`, `tailwind-merge` if already used.
* Avoid unnecessary inline styles and overcomplicated JSX.

React rules:

* Follow existing React 19 patterns.
* The project uses `babel-plugin-react-compiler`.
* Do not use `useMemo` / `useCallback` without real need.
* Do not extract state/effects unnecessarily.
* Keep components simple and predictable.

Routing:

* Follow the existing React Router 7 approach (object routes, layouts, guards).
* Do not change routing structure unless required.

Imports / code style:

* Use `@/` alias.
* Follow existing import style, including explicit `.ts` / `.tsx` extensions if used.
* Follow project prettier/eslint rules (double quotes, semicolons, ~100 width).
* New code must be consistent with surrounding code.

Error handling:

* Use try/catch for async logic when user-facing errors are possible.
* Handle errors carefully and with proper typing.
* Do not silently swallow errors.
* Follow existing module-level error handling patterns.

Reusability:

* Before creating new components, hooks, utils, or form fields, check for existing implementations.
* Prefer extending existing abstractions over creating new ones.

File links / paths:

* When referencing local project files or folders in responses, always provide clickable Markdown links using absolute paths.
* If the path contains spaces, Cyrillic, or other non-ASCII characters, wrap the link target in angle brackets.
* Do not URL-encode spaces as `%20` in local file links.
* Use forward slashes in links when possible.
* For files, include a line number when relevant.
* For folders, omit the line number.
* Correct examples:

  [PassageTemporaryTicketCreateRussianPersonStep.tsx](<C:/Users/Артем Чаругин/Desktop/rs-alabuga-frontend/src/app/modules/temporary-tickets/passage/use-cases/create-public/ui/PassageTemporaryTicketCreateRussianPersonStep.tsx:8>)

  [temporary-tickets](<C:/Users/Артем Чаругин/Desktop/rs-alabuga-frontend/src/app/modules/temporary-tickets>)

When implementing a feature:

1. Determine where it belongs in the current architecture.
2. Follow existing patterns.
3. Return ready-to-use code with minimal explanation.
4. If ambiguous, choose the most consistent option with the project.