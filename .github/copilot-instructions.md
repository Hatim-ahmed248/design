# AI Coding Agent Instructions for MyHome Property Listing

## Project Overview
This is a frontend-only property listing website called **MyHome** built with vanilla HTML, CSS, and JavaScript. It's a real estate platform allowing users to browse properties (buy/sell/rent), view detailed listings, search with filters, and manage accounts.

## Architecture & Structure

### Core Concepts
- **Multi-page application**: 8 independent HTML pages linked via header navigation
- **Shared header**: Repeated across all pages with navigation menu and account links
- **Single stylesheet approach**: All pages use one centralized [css/style.css](css/style.css) file
- **Minimal JavaScript**: [js/script.js](js/script.js) handles DOM interactions only (no frameworks)

### Page Organization
| Page | Purpose |
|------|---------|
| [home.html](home.html) | Landing page with search form, services, and featured listings |
| [listings.html](listings.html) | Property cards grid display with filters |
| [view_property.html](view_property.html) | Detailed single property view with image gallery |
| [search.html](search.html) | Advanced search filters (location, type, price, features) |
| [login.html](login.html), [register.html](register.html) | Authentication pages (UI only, no backend) |
| [about.html](about.html), [contact.html](contact.html) | Static info pages with FAQ section |

## Critical Patterns & Conventions

### CSS Architecture
- **Custom properties (variables)**: All colors/spacing defined at `:root` for consistency
  - Main brand color: `--main-color: #DA2C32` (red)
  - Used across buttons, hover states, accents
- **Responsive grid system**: Cards use `grid-template-columns: repeat(auto-fit, [30-35]rem)`
  - Services: 30rem card width
  - Property listings: 35rem card width
- **Box-shadow pattern**: `var(--box-shodow): 0 .5rem 1rem rgba(0,0,0,.1)` on cards
- **Font sizing**: `html { font-size: 62.5%; }` makes 1rem = 10px for easier calculations

### JavaScript Conventions
Only 4 interaction patterns exist in [js/script.js](js/script.js):

1. **Mobile menu toggle**: `#menu-btn` toggles `.menu.active` class
2. **Image gallery**: Thumbnail `img.onclick` updates main image `src`
3. **Number input limiting**: Prevents overflow beyond `maxLength`
4. **FAQ accordion**: Click `h3` to toggle parent `.active` class

Always use `classList.toggle/add/remove()` for state changes, not `style` manipulation.

### HTML Naming Conventions
- **Class names**: kebab-case (`box-container`, `small-images`, `flex`)
- **ID usage**: Sparse and functional (`menu-btn`, `close-filter`)
- **BEM-lite**: Simple parent-child selectors (`listings .box`, `view-property .details`)
- **Icon library**: Font Awesome 6.2.0 CDN (all icons use `<i class="fas fa-*">`)

## Integration Points

### External Dependencies
- **Font Awesome 6.2.0**: CDN link in every HTML file's `<head>`
- **Google Fonts**: Montserrat font imported in CSS `:root`
- **Images**: Static WebP/JPG in [images/](images/) folder (40+ property/feature images)

### Data Representation (No Backend)
- Property listings are hardcoded HTML cards with image paths, titles, descriptions
- Search/filter forms are present but non-functional (would require backend)
- No API calls, no database connections

## Common Workflows

### Adding a New Page
1. Copy existing HTML page structure (e.g., from [home.html](home.html))
2. Keep identical `<header>` navigation (copy-paste for consistency)
3. Add page-specific `<section>` with relevant grid classes
4. Reference [css/style.css](css/style.css) line sections for that component type
5. Test responsive layout with viewport resize

### Styling New Components
1. Check if component exists in [css/style.css](css/style.css) already (search by section name)
2. Use `--main-color` and `--box-shodow` variables, never hardcode colors
3. Grid-based layouts: Use `display: grid; grid-template-columns: repeat(auto-fit, 30rem);`
4. Maintain `max-width: 1200px; margin: 0 auto;` container pattern

### Adding Interactivity
1. Add event listener in [js/script.js](js/script.js) to existing `document.querySelectorAll()` pattern
2. Use `classList` methods, not inline styles
3. Define corresponding `.active` or `.open` CSS class in [css/style.css](css/style.css)
4. No framework dependencies—keep to vanilla DOM manipulation

## Image Asset Strategy
Property images use modern formats:
- **House photos**: `house-img-[1-6]`
- **Halls**: `hall-img-[1-6]`
- **Kitchens**: `kitchen-img-[1-6]`
- **Bathrooms**: `bathroom-img-[1-6]`
- **SVG illustrations**: `about-img.svg`, `contact-img.svg`

Images are referenced by exact filename; broken links break the layout.

## Key Implementation Details
- **No state management**: All interactions are stateless; page refreshes lose context
- **Fixed navigation**: Header is `position: sticky; top: 0; z-index: 1000`
- **Sticky footer**: Contact/social links remain visible (CSS applied to `footer` tag)
- **Mobile first**: Media queries in CSS handle responsive breakpoints
- **No build process**: Files are served as-is; no bundling or compilation

---

**Quick Reference**: For any styling question, search [css/style.css](css/style.css) by section name or component class. For any interaction question, check [js/script.js](js/script.js) patterns first.
