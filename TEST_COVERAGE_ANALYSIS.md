# Test Coverage Analysis: btab-content

## Current State

**Test coverage: 0%.** The codebase has no testing infrastructure — no test framework, no test files, no test scripts, and no test-related dependencies. The CI/CD pipeline (`deploy-production.yml`) builds the project but runs no tests before deploying to production.

### Inventory

| Category | Status |
|---|---|
| Test framework (Jest/Vitest/Playwright) | Not installed |
| Test configuration files | None |
| Test files (`*.test.*`, `*.spec.*`) | None |
| Test scripts in `package.json` | None (only `dev`, `build`, `start`, `lint`) |
| CI test step | Missing — deploys directly after build |
| Coverage reporting | None |

### Source Files (10 total)

| File | Lines | Type | Complexity |
|---|---|---|---|
| `src/components/Header.tsx` | 82 | Client component | Has state (mobile menu toggle), conditional SVG rendering |
| `src/components/Footer.tsx` | 90 | Server component | Static links, dynamic year via `new Date()` |
| `src/components/CTA.tsx` | 44 | Server component | Props interface with optional fields, conditional rendering |
| `src/app/layout.tsx` | 29 | Layout | Metadata export, font loading, component composition |
| `src/app/page.tsx` | 373 | Page | Static content, multiple sections |
| `src/app/pricing/page.tsx` | 325 | Page | Static content, metadata export |
| `src/app/products/page.tsx` | 83 | Page | Array `.map()` for product cards, `.toLocaleString()` formatting |
| `src/app/how-it-works/page.tsx` | 122 | Page | Array `.map()` for steps, mixed `month` types (string/number on line 98) |
| `src/app/api-docs/page.tsx` | 127 | Page | Static content with code blocks |
| `src/app/globals.css` | ~50 | Styles | Tailwind directives + custom classes |

---

## Recommended Test Strategy

### Priority 1: Component Unit Tests (Vitest + React Testing Library)

These are the highest-value tests for this codebase because the three shared components appear on every page.

#### Header.tsx — Interactive behavior
- Renders desktop navigation links with correct `href` values
- Mobile menu is hidden by default
- Clicking the hamburger button opens the mobile menu
- Clicking the hamburger button again closes the mobile menu
- Mobile menu contains the same links as the desktop nav
- "Get Started" link points to `https://dashboard.btab.app/register`
- SVG icon changes between hamburger and X states

#### CTA.tsx — Prop-driven conditional rendering
- Renders `title` and `primaryText`/`primaryHref` (required props)
- Renders `description` when provided, omits when not
- Renders secondary button only when both `secondaryText` and `secondaryHref` are provided
- Applies dark theme classes when `dark={true}`
- Applies light theme classes when `dark={false}` (default)

#### Footer.tsx — Content accuracy
- Renders all four column sections (Company, Product, Resources, Contact)
- All navigation links point to correct routes
- Copyright year is dynamically generated (not hardcoded)
- Email links use `mailto:` protocol

### Priority 2: Page Smoke Tests (Vitest + React Testing Library)

Verify that every page renders without crashing and contains critical content.

| Page | Key assertions |
|---|---|
| Home (`page.tsx`) | Hero heading renders, all 6 sections present, CTA renders |
| Pricing | Four pricing tiers display correct prices ($29, $79, $199, $0) |
| Products | Product cards render with correct wholesale/retail/profit calculations |
| How It Works | All 6 steps render in order |
| API Docs | Code examples render, endpoint list is complete |

### Priority 3: Link Integrity Tests

The codebase has a consistency issue that tests would catch: the **Header** links to `https://dashboard.btab.app` while the **Footer** links to `https://vendors.btab.app` for what appears to be the same destination. A link audit test should:

- Verify all internal links (`/products`, `/pricing`, `/how-it-works`, `/api-docs`) resolve to valid routes
- Verify external links are consistent across components (dashboard URL)
- Verify no broken `#signup` anchor links (used in pricing page but no corresponding anchor exists)

### Priority 4: Build & Type Safety in CI

The deploy pipeline should fail before reaching production if something is broken.

- Add `npm run lint` step to the GitHub Actions workflow (currently missing)
- Add `npm run build` with type checking (already present, but should fail the pipeline on error)
- Add a `npm test` step once tests exist

### Priority 5: Metadata / SEO Tests

Each page exports `metadata` objects. Tests should verify:

- Every page has a unique `title` and `description`
- The root layout sets the correct site-wide `title` and `keywords`
- No page is missing metadata

### Priority 6: Accessibility Tests (jest-axe)

- Each page passes automated axe accessibility checks
- The Header hamburger button has an `aria-label` (it does — verify it's not removed)
- All images (when added) have alt text

### Priority 7: E2E Tests (Playwright)

Full browser tests for the most critical user paths:

- Navigate from homepage to each page via header links
- Mobile navigation works (open menu, click link, arrive at page)
- External links (dashboard registration) have correct targets
- All pages load without console errors

---

## Potential Bugs That Tests Would Catch

During this analysis, I identified several issues that a test suite would surface:

1. **Inconsistent dashboard URLs**: `Header.tsx` links to `dashboard.btab.app` while `Footer.tsx` links to `vendors.btab.app` for the Vendor Dashboard.

2. **Mixed type in timeline data** (`how-it-works/page.tsx:98`): The `month` field is a string for most entries (`'Month 1'`, `'Month 3'`, `'Month 12'`) but a bare number `6` for the third entry. This renders as just `6` instead of `Month 6` on the page.

3. **Broken anchor links**: Several pages link to `#signup` (e.g., pricing tier buttons) but no element with `id="signup"` exists anywhere in the codebase.

---

## Recommended Setup

### Framework: Vitest + React Testing Library

Vitest is the best fit for a Next.js 15 project — it's fast, has native ESM/TypeScript support, and integrates well with the existing toolchain.

### Installation

```bash
npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

### Configuration (`vitest.config.ts`)

```ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
    globals: true,
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

### Test script (`package.json`)

```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage"
  }
}
```

### Example Test: Header

```tsx
// src/components/__tests__/Header.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import Header from '../Header'

// Mock next/link
vi.mock('next/link', () => ({
  default: ({ children, href, ...props }: any) => (
    <a href={href} {...props}>{children}</a>
  ),
}))

describe('Header', () => {
  it('renders the Btab logo linking to home', () => {
    render(<Header />)
    const logo = screen.getByText('Btab')
    expect(logo.closest('a')).toHaveAttribute('href', '/')
  })

  it('renders desktop navigation links', () => {
    render(<Header />)
    expect(screen.getByText('Products')).toBeInTheDocument()
    expect(screen.getByText('Pricing')).toBeInTheDocument()
    expect(screen.getByText('How It Works')).toBeInTheDocument()
    expect(screen.getByText('API Docs')).toBeInTheDocument()
  })

  it('mobile menu is hidden by default', () => {
    render(<Header />)
    // Desktop links are visible, mobile menu container is not rendered
    const mobileLinks = screen.getAllByText('Products')
    // Only the desktop link should be in the DOM initially
    expect(mobileLinks).toHaveLength(1)
  })

  it('toggles mobile menu on hamburger click', async () => {
    const user = userEvent.setup()
    render(<Header />)

    const toggle = screen.getByLabelText('Toggle menu')
    await user.click(toggle)

    // Mobile menu should now show duplicate links
    const productLinks = screen.getAllByText('Products')
    expect(productLinks).toHaveLength(2)

    await user.click(toggle)
    expect(screen.getAllByText('Products')).toHaveLength(1)
  })
})
```

### Example Test: CTA

```tsx
// src/components/__tests__/CTA.test.tsx
import { render, screen } from '@testing-library/react'
import CTA from '../CTA'

vi.mock('next/link', () => ({
  default: ({ children, href, ...props }: any) => (
    <a href={href} {...props}>{children}</a>
  ),
}))

describe('CTA', () => {
  it('renders required props', () => {
    render(<CTA title="Test Title" primaryText="Click Me" primaryHref="/test" />)
    expect(screen.getByText('Test Title')).toBeInTheDocument()
    expect(screen.getByText('Click Me')).toHaveAttribute('href', '/test')
  })

  it('renders description when provided', () => {
    render(<CTA title="T" primaryText="P" primaryHref="/" description="A description" />)
    expect(screen.getByText('A description')).toBeInTheDocument()
  })

  it('omits description when not provided', () => {
    const { container } = render(<CTA title="T" primaryText="P" primaryHref="/" />)
    expect(container.querySelectorAll('p')).toHaveLength(0)
  })

  it('renders secondary button only when both text and href are provided', () => {
    const { rerender } = render(
      <CTA title="T" primaryText="P" primaryHref="/" secondaryText="S" secondaryHref="/s" />
    )
    expect(screen.getByText('S')).toBeInTheDocument()

    rerender(<CTA title="T" primaryText="P" primaryHref="/" secondaryText="S" />)
    expect(screen.queryByText('S')).not.toBeInTheDocument()
  })

  it('applies dark theme when dark prop is true', () => {
    const { container } = render(
      <CTA title="T" primaryText="P" primaryHref="/" dark />
    )
    expect(container.querySelector('section')).toHaveClass('bg-btab-dark')
  })
})
```

---

## Summary

| Priority | Area | Effort | Value |
|---|---|---|---|
| P1 | Component unit tests (Header, Footer, CTA) | Low | High — catches regressions in shared components |
| P2 | Page smoke tests | Low | High — ensures pages render without crashes |
| P3 | Link integrity tests | Low | Medium — catches the dashboard URL inconsistency |
| P4 | CI test step | Minimal | High — prevents deploying broken code |
| P5 | Metadata/SEO tests | Low | Medium — prevents SEO regressions |
| P6 | Accessibility tests | Low | Medium — ensures WCAG compliance |
| P7 | E2E tests (Playwright) | Medium | Medium — validates real user flows |

The highest immediate return comes from setting up Vitest + React Testing Library and writing P1-P3 tests. These would cover all 3 shared components, catch the 3 bugs identified above, and take minimal effort given the small codebase size (~1,300 lines of source code).
