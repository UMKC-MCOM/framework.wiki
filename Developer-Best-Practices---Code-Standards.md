In developing Framework versions >= 2.x we will be following these standards:

1. Semantic Elements will be used whenever possible
    1. Sections will be used to group block level content; and when content must be listed inside the page outline.
        1. `section` must be able to be described. If not, we'll use `div`.
    2. Nav/Header/Footer will be used for grouping UMKC foundational pieces.
    3. Article may be used for elements that are independent of the overall page (reusable items).
    4. Aside may be used for content that is tangentially related to the page or site.
2. Reusable content/elements are essential to future success.
3. Strict Accessibility rules will be followed. WCAG AA is the baseline. AAA is the stretch goal.

## Code Rewrites

Elements within the current framework _will_ need to be rewritten. The above standards will be implemented when rewriting elements. We must push ourselves to focus on writing the best code for SEO, accessibility and UI/UX. Elements that do not meet our standards, will not be approved for production.

## Code Organization

Inside of this repository, we'll work in the following segments:

* Global: Code that would fall within the global scope include: header, footer, typography, etc. If it can be used on any UMKC website, it's likely a global component. These elements will be essential to resets and the highest level of site loads.
* Module: Module code is that which effects small segments of the page. Modules will be individual content elements that don't fall within a normalized version of the site. HTML content should work without styles or JS interactions where possible. JS and CSS will be compiled but should also be able to be independently used.
* System Specific: Cascade or WP only modules. Those which can be prefixed are only useful for a specific CMS implementation.

## Other notes:

* Framework Versions >= 2 will be held to the highest standards and will be subject to code reviews
* Developers should be browser testing code at build to ensure consistency
* Internet Explorer will **not** be actively supported in this and future versions