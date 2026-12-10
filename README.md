# Setya — research website

This repository hosts FRT Worlds as the main experience at https://www.setya.org/ and preserves Setya's scholarly website at https://www.setya.org/academic.html. The GitHub account name is a repository locator, not the displayed personal name.

## Structure

- index.html: full-viewport FRT Worlds entry embedding the canonical published game, with direct-play and research links.
- academic.html: original scholarly homepage, research identity and selected programs.
- research.html: research agenda, FRT and foundations of verified computation.
- results.html: three source-grounded mathematical statements.
- papers.html: manuscript bibliography with original credited authorship and status.
- method.html: research practice, reproduction instructions and source snapshots.
- style.css: shared accessible, responsive, light/dark academic layout.
- RESEARCH-SITE-DESIGN.md: editorial rationale and reference websites.

## Maintenance

Keep descriptions and claims traceable to inspected public repository versions. Preserve source author bylines. Do not add unverified degrees, institutional affiliation, publication claims, awards, theorem counts or completion status. Inspect declarations before adding mathematical restatements; distinguish formal checks, author-run evidence and external validation. Use pinned links for scientific evidence and repository links for evolving work. Keep unpublished or private projects out of the public index.

The outer website is plain HTML and CSS, with no added JavaScript, external font requests or analytics. The embedded game runs its own published application. To preview, run `python -m http.server 8000` from the repository root and open http://localhost:8000/. Check all page links and anchors, desktop/mobile, keyboard focus, contrast and reduced-motion behavior before publication.

Preserve the current CNAME, .nojekyll, Pages settings, and DNS. Publishing this site does not change FRT or other project branches. Review first-person wording and academic claims before merging.

## FRT Worlds homepage

The homepage embeds https://frt.setya.org/worlds/play/ rather than cloning or rebuilding the game. It follows the canonical FRT Pages publication, so future approved releases appear without changes here. Keep the direct-play link available if framing, storage, fullscreen or browser restrictions affect gameplay. The iframe does not confer an independent game-release acceptance. At implementation, published FRT main was 1d9a62018a0b593d133957f8cac8a8437ef10c87 with game source marker 0bd0ad477b5f30a92f46f5d397e9f5df6787464d and successful Pages run 48653699249. Stage 7 publication PR #75 remains unmerged with failed verification run 48642746458; do not present that candidate as live or bypass its gates. Test the live canonical game and embedding on desktop and mobile after deployment; direct navigation remains available. Existing game exports and data stay at the canonical game origin, subject to browser embedding/storage policies.
