# SecondShelf — Project Requirements & Development Guide

> **Tagline:** Every Book Deserves a Second Chapter.  
> **Project type:** Full-stack marketplace for pre-owned books and literature  
> **Document purpose:** This file is the single source of truth for developers and coding LLMs working on SecondShelf. Read it before planning, generating, modifying, or reviewing code.

---

## 1. Product Overview

SecondShelf is an online marketplace where people can **buy, sell, and eventually exchange pre-owned books**. It helps books find new readers, makes reading more affordable, and gives individuals a convenient way to sell books they no longer need.

SecondShelf is not a generic product store. Its experience, data model, terminology, and workflows must be designed specifically for books and their condition, authorship, editions, genres, and second-hand ownership.

### Product goals

1. Make discovering and buying pre-owned books simple and trustworthy.
2. Let registered users list books for sale with accurate descriptions and photographs.
3. Make book condition and pricing transparent before purchase.
4. Provide a reliable cart, checkout, order, and delivery-status experience.
5. Give sellers tools to manage listings and orders.
6. Give administrators the tools to moderate users, listings, and platform activity.
7. Build a maintainable, secure, responsive application suitable for a professional portfolio and future extension.

### Core value proposition

**Buy. Read. Resell. Repeat.**

A book can have more than one owner and more than one chapter in its life.

---

## 2. Scope and Priorities

Build the application in phases. Do not attempt every advanced feature at once.

### Phase 1 — MVP (must work end to end)

- Public home page and book catalogue.
- Book details page.
- Registration, login, logout, and authenticated user session.
- User profile management.
- Create, edit, publish, and remove a book listing.
- Book search, filtering, sorting, and pagination.
- Book condition and listing price.
- Shopping cart.
- Checkout and order creation.
- Buyer order history and order details.
- Seller listing management and order visibility.
- Basic admin moderation.
- Responsive UI, loading states, empty states, and error handling.

### Phase 2 — Important enhancements

- Wishlist.
- Ratings and reviews for books/sellers, with moderation.
- Seller profile and seller rating summary.
- Image upload and image validation.
- Payment gateway integration (Razorpay, subject to merchant account and test credentials).
- Order status updates and notifications.
- Admin dashboard with useful counts and management screens.

### Phase 3 — Optional differentiators

- Book exchange requests and exchange workflow.
- Recommendations based on categories and user activity.
- Recently viewed books.
- Offers or negotiated pricing.
- In-app messaging between buyer and seller, with abuse controls.
- Advanced analytics and sales reports.

**Do not present a Phase 3 feature as implemented unless it is actually complete and tested.** Keep unfinished features out of the main navigation or clearly mark them as unavailable.

---

## 3. Users and Roles

Use role-based access control. The backend must enforce permissions; hiding a button in the frontend is not security.

### Guest
Can:
- View the home page and public catalogue.
- Search, filter, sort, and view book details.
- View public seller information where appropriate.
- Register or log in.

Cannot:
- Add items to a persistent cart if the application requires authentication.
- Place orders.
- Create listings.
- Access account, seller, or admin pages.

### Registered user / Buyer
Can:
- Manage their own profile.
- Add available books to cart and wishlist.
- Place orders.
- View their own orders and order details.
- Review eligible purchases, if reviews are enabled.
- Become a seller by creating listings; a separate seller account is not required.

### Seller
A seller is a registered user who has one or more listings. Sellers can:
- Create, edit, pause, and remove their own listings, subject to order constraints.
- View their own listings and sales-related orders.
- Update allowed fulfilment statuses for orders containing their books.
- View relevant sales information.

Sellers must not:
- Edit another seller's listings.
- Change payment confirmation or refund status directly.
- Mark an order delivered without following the defined workflow.
- Purchase their own listing unless a future explicit business rule allows it.

### Admin
Can:
- View and manage users.
- Review, hide, or remove inappropriate or misleading listings.
- Manage categories and genres.
- View orders and platform-level information.
- Handle reports and moderation actions.
- Suspend accounts when justified.

Admin actions must be authenticated, authorized, and auditable. Do not expose admin APIs to ordinary users.

---

## 4. Core Business Rules

These rules are authoritative. If a feature request conflicts with them, identify the conflict before coding.

### 4.1 Book listings

Each listing represents a specific physical copy offered by a seller.

A listing should contain:
- Title.
- Author or authors.
- Description.
- Category/genre.
- Selling price.
- Original MRP, if known (optional).
- Condition.
- Edition and publication details, if known (optional).
- ISBN, if available (optional).
- Language, if known (optional).
- One or more images.
- Seller reference.
- Availability/listing status.
- Created and updated timestamps.

Conditions:
- `LIKE_NEW`
- `GOOD`
- `ACCEPTABLE`
- `HEAVILY_USED`

Listing statuses:
- `DRAFT`
- `ACTIVE`
- `PAUSED`
- `SOLD`
- `REMOVED`

Rules:
1. A listing must have a valid title, seller, condition, and non-negative price. For MVP, selling price must be greater than zero.
2. A listing must clearly describe visible damage, missing pages, highlighting, notes, or other defects.
3. The seller must have permission to edit or remove only their own listing.
4. A listing cannot be purchased when it is not `ACTIVE`.
5. A listing must not be sold to multiple buyers. Use a database transaction and appropriate locking or an atomic conditional update during checkout.
6. Once a listing is sold, it must no longer be available for purchase.
7. Do not permanently delete a listing that is referenced by an order. Preserve order history; use a status or soft-delete approach.
8. Validate all fields on both frontend and backend. Backend validation is mandatory.
9. Do not allow a seller to set an arbitrary seller ID in a request and thereby create a listing under another user's account. Derive the seller from the authenticated principal.

### 4.2 Price and currency

- Default currency: INR (₹).
- Store monetary values as a precise decimal type, never floating-point.
- Store the currency explicitly if multi-currency support may be added later.
- Display prices consistently in INR.
- Do not invent delivery fees, taxes, discounts, or platform commissions. If these are introduced, define and display the calculation clearly.
- The final order price must be calculated and validated by the backend, not trusted from the frontend.

### 4.3 Cart

- A cart contains available book listings and quantities.
- Since a listing represents one physical copy, quantity is **always 1** for each listing.
- A user cannot add the same listing more than once.
- A user cannot add their own listing.
- A listing that becomes unavailable must be removed or flagged during cart validation.
- Revalidate availability and price on the server at checkout.
- The cart total shown in the frontend is informative; the backend recalculates the authoritative total.

### 4.4 Checkout and orders

- Only authenticated users can place orders.
- Collect and validate the required delivery address and contact details.
- Create an order snapshot containing the purchased book title, seller, condition, unit price, and other necessary details at purchase time. Later listing edits must not rewrite historical order details.
- Use a database transaction when creating an order and marking listings unavailable.
- Prevent concurrent purchases of the same physical copy.
- Never mark an order paid solely because the browser redirected to a success page.
- Payment confirmation must be verified on the backend using the payment provider's trusted verification mechanism, such as a signature check and/or verified webhook.
- Do not store card numbers, CVVs, UPI PINs, or other sensitive payment credentials.
- Keep payment status separate from fulfilment/order status.

Suggested payment statuses:
- `PENDING`
- `PAID`
- `FAILED`
- `REFUNDED`

Suggested order statuses:
- `PLACED`
- `CONFIRMED`
- `PACKED`
- `SHIPPED`
- `DELIVERED`
- `CANCELLED`
- `RETURN_REQUESTED`
- `RETURNED`

Define and enforce valid status transitions in the backend. Do not allow arbitrary status changes from the client.

### 4.5 Reviews and ratings (when implemented)

- Only eligible buyers can review a completed purchase.
- Prevent duplicate reviews for the same eligible purchase unless an explicit edit policy is implemented.
- Validate rating range (for example, 1–5).
- Sanitize and moderate review text.
- Do not allow users to review their own seller account.
- Provide reporting/moderation controls.

### 4.6 Book exchange (Phase 3)

- Exchange is an optional feature and must not be confused with a normal purchase.
- An exchange request must identify the offered book and the requested book or target listing.
- Both parties must explicitly accept before an exchange is confirmed.
- Do not mark an exchange complete merely because a request was sent.
- Define cancellation, rejection, and completion states before implementation.
- Keep exchange records separate from purchase/payment orders.

---

## 5. Main User Journeys

### Buyer journey
1. Open the home page.
2. Browse or search for a book.
3. Apply filters and open the book details page.
4. Review price, condition, description, photos, and seller information.
5. Sign in if required.
6. Add the book to the cart.
7. Review cart and delivery details.
8. Complete checkout and payment (when payment integration is enabled).
9. See an order confirmation based on server-verified order/payment state.
10. Track the order from the account area.

### Seller journey
1. Register or sign in.
2. Open the seller/listing area.
3. Create a listing and upload photographs.
4. Preview and publish the listing.
5. Manage, pause, or edit the listing while it remains eligible.
6. View orders containing their books.
7. Update permitted fulfilment statuses.
8. Review sales history.

### Admin journey
1. Sign in using an admin account.
2. Open the protected admin dashboard.
3. Review users, listings, reports, and orders.
4. Take authorized moderation actions.
5. See clear success/error feedback and an audit record for important actions.

---

## 6. Pages and UI Requirements

### Public pages
- `/` — Home page.
- `/books` — Catalogue with search, filters, sorting, and pagination.
- `/books/:id` — Book details.
- `/login` — Login.
- `/register` — Registration.
- `/about` — About SecondShelf.
- `/contact` — Contact/help information.
- `/privacy` and `/terms` — Legal information when ready for public use.

### Authenticated pages
- `/cart` — Shopping cart.
- `/checkout` — Checkout.
- `/account` — Account overview.
- `/account/profile` — Profile management.
- `/account/orders` — Buyer's order history.
- `/account/orders/:id` — Order details.
- `/sell` — Create a listing.
- `/seller/listings` — Manage own listings.
- `/seller/listings/:id/edit` — Edit own listing.
- `/seller/orders` — Seller's relevant orders.
- `/wishlist` — Wishlist, when implemented.

### Admin pages
- `/admin` — Dashboard.
- `/admin/books` — Listing moderation.
- `/admin/users` — User management.
- `/admin/orders` — Order management.
- `/admin/categories` — Category management.
- `/admin/reports` — Reports and moderation queue.

Protect routes in the frontend for user experience, but always enforce authorization on the backend.

### UI/UX standards

- Responsive layouts for mobile, tablet, and desktop.
- Consistent spacing, typography, buttons, forms, and cards.
- Accessible labels and keyboard-friendly interactions.
- Clear loading, empty, success, and error states.
- Confirmation before destructive actions.
- Useful form validation messages.
- Avoid layout shifts and broken image placeholders.
- Use a coherent visual identity: warm off-white/beige, dark brown, and restrained green accents are a suggested starting palette, not a hard-coded requirement.
- Keep the interface focused on books; avoid generic marketplace clutter.

---

## 7. Recommended Technology Stack — MERN with Next.js

The approved backend/data stack remains **MongoDB + Express.js + Node.js**, and the browser application uses **React through Next.js**. This is still a JavaScript full-stack architecture commonly grouped under MERN, with Next.js providing the React framework. Do not introduce Java, Spring Boot, PostgreSQL, or a different database layer unless the project owner explicitly approves a future migration.

### Frontend — Next.js and React
- Next.js with the App Router, React, and TypeScript, matching the existing starter in `apps/web`.
- Use the existing `app/` directory for route segments, layouts, loading/error UI, and route-level composition.
- Use Next.js navigation and routing; do not add React Router unless there is a clear, approved reason.
- Keep reusable UI components in the existing `packages/ui` package when they are genuinely shared by multiple apps; keep page- or feature-specific components inside `apps/web`.
- Use the repository's existing styling setup after inspecting its dependencies and configuration. Do not assume Tailwind CSS is installed; CSS Modules and global CSS are present in the starter structure.
- Redux Toolkit only for genuinely shared client state; keep local UI state local. Consider React Context or server-side data fetching where simpler.
- Use a centralized API/service layer for calls to the Express API.
- React Hook Form and a consistent validation library may be added when needed; inspect installed dependencies before using them.

### Backend — Node.js and Express.js
- Node.js runtime with Express.js for REST APIs.
- Organize backend code into routes, controllers, services, models, middleware, validators, and configuration.
- Keep business rules in service functions, not route handlers or controllers.
- Use asynchronous error handling and centralized Express error middleware.
- Validate request parameters, body, and query values on the server (for example, with Zod, Joi, or express-validator; choose one consistently).
- Use Mongoose as the MongoDB object-document mapper unless the repository explicitly chooses the native MongoDB driver.
- Use bcrypt/bcryptjs or another maintained password-hashing implementation for passwords.
- Use JWT or secure cookie-based sessions only after choosing and documenting the authentication strategy.

### Database — MongoDB
- MongoDB is the system of record; use Mongoose schemas/models if Mongoose is selected.
- Model references and embedded snapshots deliberately. Embed immutable order-item and delivery-address snapshots where historical accuracy is required; use references for independently managed users, listings, and categories where appropriate.
- Add schema validation, unique indexes, and query indexes based on real access patterns.
- Use MongoDB transactions for multi-document checkout operations when running on a replica set or supported deployment. Do not assume transactions work on a standalone local MongoDB server.
- Prevent double-selling with conditional atomic updates and/or transactions. A listing must transition from `ACTIVE` to a reserved/sold state only if it is still available.
- Store monetary amounts as integer paise (recommended for INR) or a carefully validated Decimal128 representation; never use JavaScript floating-point arithmetic as the authoritative money calculation.

### External services
- Cloudinary (or another explicitly selected provider) for book images. Upload credentials and signed upload operations must remain server-side.
- Razorpay for payments, only after test credentials and server-side signature/webhook verification are configured.
- Email provider only when notification requirements are defined.

### Development tools and monorepo
- Git and GitHub.
- **pnpm** is the repository package manager. Use `pnpm` commands and keep `pnpm-lock.yaml` as the single lockfile. Do not introduce npm or Yarn lockfiles.
- **Turborepo** orchestrates scripts across workspace packages; it does not replace pnpm, React, Express, or Node.js.
- `pnpm-workspace.yaml` defines which folders belong to the pnpm workspace.
- `turbo.json` defines task pipelines and caching behaviour.
- Postman or an equivalent API client for backend testing.
- Environment variables for secrets and environment-specific configuration; commit only `.env.example` files with placeholders.
- Docker may be introduced for reproducible MongoDB/local services, but is not mandatory unless the repository is configured for it.

**Important:** Inspect the actual repository, package files, installed dependencies, and scripts before writing setup instructions or code. Do not assume a library is installed because it is listed here. Use the existing pnpm workspace and Turborepo configuration rather than replacing it without a reason.

---

## 8. Architecture and Code Organization

Use a clear separation of concerns. The repository is organized as a **pnpm + Turborepo monorepo**. Keep independently runnable applications inside `apps/` and reusable workspace packages inside `packages/`.

### Verified repository structure (current)

The project owner has confirmed the following structure. This is the actual Turborepo starter layout at the time of this document update:

```text
ECOM/
├── apps/
│   ├── docs/                  # Next.js documentation app from the starter
│   │   ├── app/
│   │   ├── public/
│   │   └── package.json
│   └── web/                   # Next.js application for SecondShelf
│       ├── app/
│       │   ├── fonts/
│       │   ├── favicon.ico
│       │   ├── globals.css
│       │   ├── layout.tsx
│       │   ├── page.module.css
│       │   └── page.tsx
│       ├── public/
│       ├── eslint.config.js
│       ├── next.config.js
│       ├── next-env.d.ts
│       ├── package.json
│       └── tsconfig.json
├── packages/
│   ├── eslint-config/          # Shared lint configuration
│   ├── typescript-config/      # Shared TypeScript configuration
│   └── ui/                     # Shared UI package from the starter
│       └── src/
│           ├── button.tsx
│           ├── card.tsx
│           └── code.tsx
├── node_modules/
├── .gitignore
├── .npmrc
├── AGENTS.md
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── README.md
└── turbo.json
```

`apps/web` and `apps/docs` are present and use the Next.js App Router with TypeScript. `packages/eslint-config`, `packages/typescript-config`, and `packages/ui` are also present. The `apps/api` backend is **not present in the confirmed tree yet**. Add it when beginning backend implementation, and register it in the pnpm workspace using the repository's existing conventions.

The `docs` app is the starter's documentation site; do not treat it as the SecondShelf storefront. The `web` app is the SecondShelf frontend. Inspect each `package.json`, `pnpm-workspace.yaml`, `turbo.json`, and package exports before changing scripts or dependencies. Keep `AGENTS.md` consistent with this requirements document; if instructions conflict, ask the project owner which one should take precedence.

### Intended application layout

```text
apps/
  docs/                        # Existing Turborepo documentation app
  web/                         # Existing Next.js + React + TypeScript storefront
  api/                         # Planned Node.js + Express REST API

packages/
  eslint-config/               # Existing shared ESLint configuration
  typescript-config/           # Existing shared TypeScript configuration
  ui/                          # Existing shared UI package; reuse selectively
```

Do not create another frontend app or replace the existing Next.js app with Vite. The `web` and future `api` applications should each have their own `package.json`. Reuse shared packages only where code/configuration is genuinely shared.

### Frontend suggested structure (Next.js App Router)

Keep route files and layouts in `app/`. Organize domain-specific implementation into feature folders as the app grows. One possible structure is:

```text
apps/web/
  app/
    (public)/
      page.tsx
      books/
    (auth)/
      login/
      register/
    (account)/
      account/
      cart/
      checkout/
    seller/
    admin/
    api/                       # Only if Next.js route handlers are deliberately needed
    layout.tsx
    globals.css
  components/
    common/
    layout/
    books/
    forms/
  features/
    auth/
    books/
    cart/
    orders/
    seller/
    wishlist/
    admin/
  services/
    api/
  hooks/
  lib/
  types/
```

This is a suggested future organization, not a requirement to create every folder immediately. Use `.tsx` for React components and `.ts` for TypeScript utilities. Avoid duplicating components that already belong in `packages/ui`.

### Backend suggested structure

```text
apps/api/
  src/
    config/             # database, environment, third-party services
    models/             # Mongoose schemas/models
    routes/             # Express route definitions
    controllers/        # HTTP request/response handling
    services/           # business rules and workflows
    middleware/         # authentication, authorization, errors, uploads
    validators/         # request validation schemas
    utils/              # focused shared helpers
    app.js              # Express app configuration
    server.js           # process startup and database connection
  tests/
```

Adapt names to the existing repository; do not restructure everything without reason.

Adapt package and folder names to the existing repository rather than restructuring everything without reason.

### Backend responsibilities

- **Routes:** Define HTTP methods, paths, middleware, and controller handlers.
- **Controllers:** Parse validated request data and return HTTP responses; keep business logic out.
- **Services:** Own business rules, multi-step workflows, and transaction boundaries.
- **Models:** Define Mongoose schemas, validation, indexes, and database interactions.
- **Middleware:** Authentication, authorization, upload handling, rate limiting, and centralized error handling.
- **Validators:** Validate request bodies, route parameters, and query strings.
- **Config:** Centralize environment and third-party service configuration.

Do not add a separate repository layer unless it meaningfully improves the existing codebase.

### Frontend responsibilities

- **Pages:** Route-level composition.
- **Components:** Reusable UI.
- **Features:** Domain-specific UI and state.
- **Services:** API communication.
- **Store:** Shared application state.
- **Hooks/utils:** Reusable behaviour and pure helper functions.

Do not put all application logic into one large component or controller.

---

## 9. Data Model — Initial Domain Design

Treat this as a starting point. Inspect requirements and define relationships and constraints before creating migrations.

### User
Possible fields:
- `id`
- `name`
- `email` (unique)
- `password_hash`
- `phone` (optional, subject to privacy requirements)
- `role` (`USER`, `ADMIN`)
- `status` (`ACTIVE`, `SUSPENDED`)
- `created_at`
- `updated_at`

A user can be both a buyer and a seller. Avoid creating separate buyer and seller accounts unless a real requirement emerges.

### Address
- `id`
- `user_id`
- recipient name
- phone
- address lines
- city
- state
- postal code
- country
- optional label/default indicator

### Category
- `id`
- `name`
- `slug`
- `description`
- `active`

### BookListing
- `id`
- `seller_id`
- `category_id`
- `title`
- `author`
- `description`
- `condition`
- `selling_price`
- `original_mrp` (nullable)
- `isbn` (nullable)
- `language` (nullable)
- `edition` (nullable)
- `publication_year` (nullable)
- `status`
- timestamps

### BookImage
- `id`
- `listing_id`
- `image_url`
- `storage_public_id` (if supported by provider)
- `display_order`

### CartItem
- `id`
- `user_id`
- `listing_id`
- `created_at`

Enforce one cart entry per user/listing pair.

### WishlistItem
- `id`
- `user_id`
- `listing_id`
- `created_at`

Enforce one wishlist entry per user/listing pair.

### Order
- `id`
- `buyer_id`
- `order_number`
- `subtotal`
- `delivery_fee` (only if defined)
- `total_amount`
- `currency`
- `payment_status`
- `order_status`
- delivery-address snapshot
- timestamps

### OrderItem
- `id`
- `order_id`
- `listing_id` (nullable only if deletion policy requires it)
- seller reference/snapshot as appropriate
- book title snapshot
- condition snapshot
- unit price snapshot

### Payment
- `id`
- `order_id`
- provider
- provider order/payment references
- amount
- currency
- status
- verified timestamp
- safe metadata only (never payment secrets)

### Review (Phase 2)
- `id`
- `reviewer_id`
- `seller_id` and/or `listing_id`
- `order_item_id`
- rating
- comment
- moderation status
- timestamps

### ExchangeRequest (Phase 3)
Define only after exchange rules and lifecycle are agreed.

Use appropriate indexes for frequently searched fields, such as listing status, category, title, author, seller, and order ownership. Avoid adding indexes without considering actual query patterns.

---

## 10. API Design Guidelines

Use RESTful APIs with consistent naming and response conventions. The routes below are illustrative; finalize them before implementation and keep frontend/backend contracts aligned.

### Authentication
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/refresh` (only if refresh-token architecture is implemented)
- `POST /api/auth/logout` (if server-side token/session invalidation is implemented)
- `GET /api/auth/me`

### Books
- `GET /api/books`
- `GET /api/books/:id`
- `POST /api/books`
- `PUT /api/books/:id`
- `PATCH /api/books/:id/status`
- `DELETE /api/books/:id` (soft removal where appropriate)

### Cart
- `GET /api/cart`
- `POST /api/cart/items`
- `DELETE /api/cart/items/{listingId}`
- `DELETE /api/cart`

### Orders
- `POST /api/orders`
- `GET /api/orders/my`
- `GET /api/orders/:id`
- `GET /api/seller/orders`
- `PATCH /api/seller/orders/:id/status` (restricted transitions only)

### Wishlist
- `GET /api/wishlist`
- `POST /api/wishlist/items`
- `DELETE /api/wishlist/items/{listingId}`

### Admin
- `GET /api/admin/users`
- `PATCH /api/admin/users/:id/status`
- `GET /api/admin/books`
- `PATCH /api/admin/books/:id/moderation`
- `GET /api/admin/orders`

API rules:
1. Use DTOs for incoming and outgoing data.
2. Validate all input on the backend.
3. Return appropriate HTTP status codes.
4. Use pagination for catalogue and admin lists.
5. Never trust client-supplied prices, roles, seller IDs, payment states, or ownership claims.
6. Return a consistent error structure with a safe, useful message.
7. Avoid leaking stack traces, SQL details, secrets, or internal implementation details.
8. Document endpoints and request/response examples as the API grows.

---

## 11. Security and Privacy Requirements

Security is part of the feature, not a final polish task.

- Hash passwords with bcrypt/bcryptjs or another maintained password-hashing algorithm (never store plaintext passwords).
- Never commit secrets, API keys, JWT secrets, database passwords, or payment credentials.
- Use environment variables and provide an `.env.example` containing placeholders only.
- Enforce authorization on every protected backend operation.
- Prevent IDOR: users must not access or modify another user's private records by changing an ID.
- Validate and sanitize user input.
- Restrict upload file types, file size, and image count; do not trust file extensions alone.
- Prevent NoSQL injection: validate input types, never pass untrusted query objects directly to MongoDB/Mongoose filters, and avoid unsafe dynamic query construction.
- Configure CORS narrowly for known frontend origins.
- Use HTTPS in production.
- Avoid logging passwords, tokens, payment secrets, or unnecessary personal data.
- Apply rate limiting or abuse protection to authentication and sensitive endpoints before production.
- Use secure cookie/token storage based on the chosen authentication architecture. Do not casually store long-lived sensitive tokens in localStorage without evaluating XSS risk.
- Verify payment webhooks/signatures on the backend.
- Do not expose private user details to public catalogue endpoints.
- Provide a clear account/data handling policy before production launch.

---

## 12. Validation and Error Handling

Every important form needs both client-side usability validation and server-side authoritative validation.

Examples:
- Email must be valid and unique.
- Password must meet the defined password policy.
- Price must be a valid positive monetary amount.
- Title and author must not be blank.
- Description must have a sensible maximum length.
- Image type and size must be restricted.
- Postal code and phone validation should match the supported region without assuming all users follow one format.
- Listing must still be active at checkout.
- A user must own the listing they are editing.
- An order must belong to the buyer or be accessible to its seller/admin under defined rules.

Use a global frontend error-handling approach and centralized backend exception handling. Show users actionable messages without exposing technical internals.

---

## 13. Testing Requirements

Do not consider a feature complete merely because the happy path works.

### Backend tests
- Service unit tests for business rules.
- Controller/API tests for validation and authorization.
- Repository/integration tests for database constraints.
- Tests for concurrent purchase prevention.
- Tests for order totals and payment verification behaviour.
- Tests for invalid order-status transitions.

### Frontend tests
- Component tests for important forms and interactions.
- Tests for loading, empty, and error states.
- Tests for protected navigation and role-aware UI.
- Tests for cart and checkout flows where practical.

### Minimum manual test scenarios
1. Guest can browse but cannot create a listing or place an order.
2. User can register and log in.
3. User A cannot edit User B's listing.
4. User cannot purchase their own listing.
5. Unavailable listings cannot be purchased.
6. Two buyers cannot successfully purchase the same one-copy listing.
7. Changing a price in browser tools does not change the server-calculated order total.
8. A failed or unverified payment is not marked paid.
9. A user cannot view another buyer's private order.
10. Admin-only APIs reject ordinary users.
11. Invalid images and oversized uploads are rejected.
12. Historical order details remain accurate after a listing is edited or removed.

---

## 14. Git, Repository, and Collaboration Rules

- Use meaningful, focused commits.
- Commit working increments rather than one enormous final commit.
- Use feature branches for substantial changes.
- Do not commit `node_modules`, build output, IDE caches, local database files, or secrets.
- Keep `.gitignore` updated.
- Keep README setup instructions accurate.
- Do not rewrite or delete another person's work without understanding its purpose.
- Before changing shared API contracts or database schemas, inspect all affected code.
- Prefer small pull requests/changes that are easy to review.
- Never force-push shared branches unless explicitly agreed.

Suggested branch names:
- `main` — stable branch.
- `develop` — integration branch, if the team needs one.
- `feature/authentication`
- `feature/book-listings`
- `feature/cart-checkout`
- `fix/order-validation`

Suggested commit style:
- `feat: add book listing creation`
- `fix: prevent duplicate cart items`
- `test: cover listing ownership checks`
- `docs: update local setup instructions`
- `refactor: extract book service`

---

## 15. Instructions for Any Coding LLM

The following rules apply whenever an LLM assists with this repository.

### Before writing code
1. Read this file fully.
2. Inspect the current repository structure, package files, dependencies, existing code, and Git status.
3. Identify the exact feature or bug being addressed.
4. Check whether related components, APIs, entities, migrations, or tests already exist.
5. State the files likely to change and the implementation approach before making a broad change.
6. Ask a concise clarification if a genuinely important requirement is ambiguous. Do not invent business rules.

### While writing code
1. Follow the existing architecture and naming conventions.
2. Make the smallest coherent change that solves the requested task.
3. Keep frontend and backend API contracts consistent.
4. Put business rules in backend services, not only in React components.
5. Use DTOs and validation rather than exposing entities directly.
6. Use transactions for operations that must succeed or fail together.
7. Handle loading, empty, success, and failure states in the UI.
8. Write or update tests for business-critical behaviour.
9. Use readable, maintainable code. Prefer clarity over cleverness.
10. Reuse existing dependencies and components where appropriate.
11. Update documentation when setup, API behaviour, or environment configuration changes.

### After writing code
1. Run relevant tests and builds when possible.
2. Report exactly which checks were run and whether they passed.
3. Mention checks that could not be run and why.
4. Summarize changed files and important behaviour.
5. Identify any remaining limitations or follow-up work.
6. Never claim that code was tested, deployed, or working unless that was actually verified.

### Do not
- Do not generate the entire application in one unreviewable response.
- Do not replace the chosen stack without approval.
- Do not introduce a new library when an existing dependency already solves the problem, unless there is a clear reason.
- Do not create duplicate components, API clients, entities, or utility functions without checking existing ones.
- Do not use mock data as if it were production data.
- Do not hard-code secrets, user IDs, payment states, prices, or environment-specific URLs.
- Do not bypass backend validation for convenience.
- Do not put business logic in controllers or oversized React components.
- Do not silently change database schemas or delete existing data.
- Do not make destructive Git, database, or file operations without explicit approval.
- Do not add fake testimonials, fake ratings, fake sales counts, or misleading claims.
- Do not mark incomplete features as complete.
- Do not silently change this requirements document. Propose changes and explain their impact first.

### Handling conflicts
If existing code conflicts with this document:
1. Do not blindly overwrite the existing implementation.
2. Explain the conflict and inspect the affected dependencies.
3. Recommend the smallest safe migration.
4. Wait for approval if the change is destructive, architectural, or affects stored data.

---

## 16. Definition of Done

A feature is complete only when all relevant items below are satisfied:

- The intended user can perform the feature's main workflow.
- Unauthorized users cannot perform restricted actions.
- Input is validated on the backend.
- Loading, empty, success, and failure states are handled where applicable.
- Data is persisted correctly and database constraints support the rules.
- Important edge cases have been tested.
- No secrets or sensitive data are exposed.
- Existing functionality has not been unintentionally broken.
- Relevant tests/builds pass, or unrun checks are clearly reported.
- Documentation is updated if behaviour or setup changed.

For a business-critical feature such as checkout, security, transaction safety, and failure handling are mandatory—not optional polish.

---

## 17. Suggested Implementation Roadmap

Build in this order, validating each milestone before moving on.

### Milestone 0 — Repository and foundation
- Create repository structure with separate frontend and backend applications (or the agreed monorepo layout).
- Use the existing Next.js + React + TypeScript app in `apps/web`; add the Node.js + Express backend in `apps/api` when ready.
- Configure MongoDB locally or use an approved hosted MongoDB deployment.
- Add environment configuration and `.env.example`.
- Add formatting/linting conventions and consistent package-manager lockfiles.
- Confirm frontend can call a simple Express health endpoint.

### Milestone 1 — Authentication and users
- Design the Mongoose User schema and required indexes.
- Implement registration and login.
- Add password hashing, authentication middleware, and security configuration.
- Implement current-user endpoint.
- Add frontend auth screens and session handling.
- Test authorization and ownership.

### Milestone 2 — Book catalogue and listings
- Design Category, BookListing, and image-related Mongoose schemas and indexes.
- Implement public catalogue and book details.
- Implement seller listing CRUD.
- Add condition, price, status, and validation rules.
- Add search, filters, sorting, and pagination.
- Add image storage integration.

### Milestone 3 — Cart and wishlist
- Implement cart APIs and UI.
- Enforce one-copy listing and ownership rules.
- Implement wishlist if included in the MVP schedule.

### Milestone 4 — Orders and checkout
- Design order and order-item snapshots.
- Implement transactional order creation.
- Prevent double purchase under concurrent requests.
- Add delivery-address handling.
- Implement payment integration in test mode.
- Verify payment on the backend.
- Add buyer and seller order views.

### Milestone 5 — Admin and quality
- Add admin authorization and dashboard.
- Add moderation tools.
- Add automated tests for critical rules.
- Improve responsive design, accessibility, and error states.
- Update README and add demo instructions.

### Milestone 6 — Enhancements
- Add reviews, exchange, recommendations, and notifications one at a time.
- Define acceptance criteria and tests for each before implementation.

---

## 18. Environment and Configuration

Keep local secrets out of Git. An `.env.example` may document variable names with placeholder values. Actual names may be adapted to the repository, but frontend and backend variables must remain separate.

Illustrative configuration:

```env
# Frontend (Next.js; NEXT_PUBLIC_ variables are exposed to the browser)
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000/api

# Backend
PORT=5000
NODE_ENV=development
CLIENT_ORIGIN=http://localhost:5173
MONGODB_URI=mongodb://127.0.0.1:27017/secondshelf
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=...
COOKIE_SECRET=replace_with_a_long_random_secret

# Image storage
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Payment provider
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=
```

Never put private backend secrets in variables prefixed with `NEXT_PUBLIC_`; Next.js exposes these values to browser code. Only explicitly publishable keys may be placed in frontend variables. Validate required environment variables at backend startup and fail clearly when mandatory configuration is missing.

---

## 19. Product and Engineering Principles

Use these principles to make trade-offs:

1. **Trust before growth:** Accurate book condition, reliable listings, and safe checkout matter more than flashy features.
2. **One physical copy means one successful sale:** Concurrency and inventory correctness are essential.
3. **Backend is authoritative:** The server decides permissions, prices, availability, order state, and payment state.
4. **Build in vertical slices:** Complete a small user journey end to end instead of building disconnected screens.
5. **Keep it understandable:** Prefer maintainable code that a student developer and future teammate can explain.
6. **Be honest:** Never display fabricated data or claim an integration works when it is mocked.
7. **Design for extension, not speculation:** Keep the MVP clean; do not over-engineer hypothetical future features.
8. **Protect user data:** Collect only information needed for the feature and expose it only to authorized users.

---

## 20. Current Project Decisions and Open Decisions

Treat the following as the current baseline:

- Product name: **SecondShelf**
- Tagline: **Every Book Deserves a Second Chapter.**
- Core purpose: marketplace for pre-owned books.
- Primary actions: buy and sell.
- Exchange: planned enhancement, not assumed to be part of the first release.
- Stack: MERN (MongoDB + Express.js + React.js + Node.js).
- Repository architecture: pnpm workspace + Turborepo monorepo.
- Current repository setup confirmed: pnpm + Turborepo monorepo with `apps/docs`, `apps/web`, `packages/eslint-config`, `packages/typescript-config`, and `packages/ui`.
- Frontend: existing `apps/web` Next.js App Router application using React + TypeScript.
- Documentation site: existing `apps/docs` Next.js application from the Turborepo starter; it is not the SecondShelf storefront.
- Backend: planned `apps/api` Node.js + Express.js application; it is not present in the confirmed structure yet.
- Database: MongoDB, using Mongoose unless the repository explicitly selects the native driver.
- State management: Redux Toolkit where shared state is needed.
- Image storage: Cloudinary, subject to setup.
- Payment: Razorpay, subject to setup and verification.

The following decisions must be made explicitly before the related feature is implemented:
- Whether guest carts are supported or login is required before adding to cart.
- Delivery/shipping provider and fee calculation.
- Cancellation, return, and refund policy.
- Whether a seller can fulfil orders from multiple buyers at once.
- Whether the platform charges a seller commission.
- Supported delivery regions.
- Whether phone verification or email verification is required.
- Exact authentication token/session strategy.
- Final API response and error format.

Do not silently invent answers to these open decisions. For an MVP, choose the simplest safe behaviour, document the decision, and get the project owner's approval.

---

## Final Instruction

**SecondShelf must be built as a trustworthy, book-specific, full-stack marketplace—not merely a collection of CRUD pages.** Prioritize the complete buyer and seller journeys, enforce business rules on the backend, protect user data, and keep the codebase modular and testable.

Whenever you work on this project, use this document as the baseline and make changes incrementally.
