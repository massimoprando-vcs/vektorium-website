# December LinkedIn publication

## Goal and specification

Publish Vektorium's 3 December 2026 LinkedIn post under Blog in English,
French, Italian, German, Spanish, Portuguese, Japanese and Korean, following
the existing publication format. The user's request is the specification.

## Global constraints

- Preserve the original English post; keep editorial feedback in the chat.
- Reuse the existing article layout, author illustration and author NSA link.
- Preserve all existing translations and posts; add only the new content.
- No changes to security, consent, analytics, routing architecture or demo.
- Use the existing GitHub/Vercel preview, review and production workflow.

### Task 1: Publish the new multilingual article

Files: new `insight-own-your-keys.html`, new original illustration under
`assets/blog/`, `blog.html`, build inventory, locale catalogues, affected
font subsets and existing inventory assertions/documentation.

Interfaces: English source extraction produces stable unit IDs consumed by
seven translators; the build consumes those catalogues and font subsets.

1. Update the existing public-manifest assertion for the new page, then run
   `npm run test:build`. Expected: fails because the new manifest entry is absent.
2. Add the article and featured card, regenerate the source catalogue, and
   translate only new units. Preserve all old values and executable bytes.
3. Update current inventory counts and regenerate Japanese/Korean font subsets
   if needed. Expected: 40 content pages, 320 localized content URLs, 322 HTML
   files, 40 search entries per language, no missing translation/glyph.
4. Run `npm run check`, privacy/search/localization/build/integration tests and
   the production build. Expected: all checks pass, no missing asset or link.
5. Independent whole-change review, publish bounded GitHub objects and PR,
   verify desktop/mobile Vercel preview, merge the reviewed head and verify
   all eight live articles/blog cards/search entries/sitemap entries.

Verification: `npm run check && npm run test:privacy && npm run test:search &&
npm run test:localization && npm run test:build && npm run test:integration`.

Ruling: This is a content publication, not a behavior change. Existing build,
localization, privacy and integration gates provide the regression coverage;
do not add permanent prose-snapshot tests just to satisfy process.
