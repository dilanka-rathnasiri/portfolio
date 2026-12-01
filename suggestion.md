# Portfolio modernization suggestions

## Direction

Present Dilanka Rathnasiri as a backend and cloud engineer who builds reliable services and the infrastructure around them. Use a clean editorial style: warm off-white background, deep navy text, restrained blue-green accents, clear typography, and generous spacing. Keep the page focused on evidence of engineering work rather than decorative effects.

## Recommended page structure

1. **Header and navigation** — name/monogram, links to Work, Experience, Writing, and a clear Contact action. Keep it compact and usable on mobile.
2. **Hero** — “Backend engineer building dependable systems” with a short introduction, location-neutral contact links, and buttons for GitHub and LinkedIn. Use the supplied portrait only if it looks current and works well at small sizes.
3. **Selected work** — lead with projects that best demonstrate backend, cloud, and infrastructure strengths: `py-sse-client`, `otp-cli-utils`, `simple-k8s`, `terraform-aws-ec2`, and `s3-with-versioning`. Explain each project's purpose in plain language and link directly to its repository. Keep the remaining projects available in a compact list or a later “More projects” area.
4. **Experience** — show the three roles at GTN Tech and Persistent Systems in reverse chronological order. The current data has titles and dates only; add a few verified impact statements and technologies per role before presenting this as a detailed work history. Do not invent metrics or responsibilities.
5. **Capabilities** — group the existing skills into backend development, cloud and infrastructure, data and messaging, and operations. Give the strongest relevant technologies more visual weight without implying proficiency levels that are not in the data.
6. **Writing** — highlight a few Dev.to posts on Kubernetes, authentication, and AWS, with a link to the full writing archive.
7. **Education and credentials** — include the University of Moratuwa degree and Azure Fundamentals credential. The AWS Solutions Architect Associate entry is dated January 2023–January 2026; confirm whether it has been renewed before describing it as active.
8. **Contact/footer** — use the provided LinkedIn, GitHub, and Dev.to links, plus a direct email or resume link if you want to share those.

## Design and content recommendations

- Use a single-page flow with meaningful section headings and working anchor links. Make the primary call to action obvious without turning every section into a button.
- Keep the page responsive, keyboard-friendly, and readable at zoom. Use semantic landmarks, visible focus styles, sufficient contrast, descriptive link text, and a reduced-motion-aware approach if motion is added.
- Keep the visual system consistent: one display face and one body face at most, a restrained color palette, consistent card borders, and a readable content width.
- Avoid skill meters, unsupported impact numbers, oversized gradients, and hover-only information. These either imply facts absent from the source data or reduce clarity.
- Use local assets where practical. Optimize the portrait, give it useful alternative text (or empty alt text if decorative), and avoid loading large imagery before it is needed.

## Modernization sequence based on `.agent/plans/modernization_plan.md`

1. **Foundation:** remove PrimeNG only after checking every import and component that depends on it; verify Tailwind configuration and global styles. Keep the existing Angular theme service if it already supports the desired behavior, and check persistence and initial theme flash before adding another implementation.
2. **Shell and navigation:** build the page container, responsive navigation, and clear anchor behavior. For the mobile menu, include keyboard operation, an accessible name/state, and sensible close behavior.
3. **Hero and profile:** refine the introduction, portrait treatment, service summary, and contact actions.
4. **Evidence:** present experience, selected projects, and grouped skills. Add verified role/project details as content becomes available.
5. **Supporting sections:** add education, current credentials, articles, social links, and footer.
6. **Polish:** check responsive layouts, accessibility, image loading, contrast, and production output before deployment.

## Decisions to settle before implementing the full redesign

- Confirm whether the visual direction should stay light and editorial or use a dark theme as the default.
- Confirm whether the AWS certification is current, and provide any role/project achievements you want included.
- Decide whether a resume PDF and email address should be linked publicly.
- Review the draft preview in `portfolio-preview.html`; it is a standalone concept file and does not change the Angular app.
