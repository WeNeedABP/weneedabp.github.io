# Krylov-Safonov regularity theory

A minimal academic website organized by elliptic, parabolic, kinetic, and hypoelliptic topics, with expositions and AI-generated source material in Krylov–Safonov regularity theory.

## GitHub Pages

Intended repository: `WeNeedABP/weneedabp.github.io`.
Intended public URL: https://weneedabp.github.io/

In **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**. The site is static HTML and CSS with MathJax for formulas; it requires no build step or package installation. `.nojekyll` tells GitHub Pages to serve these static files directly.

All internal links are relative, so the same files also work at a project-site URL before the repository is renamed.

## Pages

- `index.html`: project, team, and invitation to collaborate.
- `elliptic.html`: ABP without ABP, the Pucci conjecture, and the AI-assisted nonlocal ABP exposition.
- `parabolic.html`: the parabolic ABP-without-ABP argument.
- `kinetic.html`: ABP without ABP, the kinetic Krylov–Safonov theorem, the kinetic Pucci conjecture, and the nonlocal case, with direct subtopic navigation.
- `hypoelliptic.html`: ABP without ABP in step-two Carnot groups, Heisenberg, and Grushin settings, with AI-assisted Heisenberg and Carnot-group expositions.
- `human.html`: redirects old exposition links to the Elliptic topic page.
- `ai.html`: source material, currently AI-generated results, ordered from oldest to newest and separated by horizontal rules.
- `prompt-kinetic-krylov-safonov.html`: kinetic result prompt and research-procedure download.
- `prompt-kinetic-pucci-conjecture.html`: the original kinetic Pucci prompt, including its research instructions, and links to the original manuscript.
- `prompt-pucci-conjecture.html`: Pucci conjecture prompt and research-procedure downloads.
- `prompt-pucci-conjecture-d3.html`: dimension-three Pucci conjecture prompt and research-procedure downloads.
- `prompt-adjoint-llogl.html`: adjoint L log L prompt and research-procedure downloads.
- `prompt-carnot-abp-general.html`: initial and follow-up prompts for the Carnot-group adjoint ABP proof.
- `assets/style.css`: shared styling.
- `assets/mathjax-config.js`: shared formula-rendering configuration.
- `assets/files/`: original source ZIPs, exposition PDFs and LaTeX sources, research-procedure Markdown files, and plain-text prompts.

The previously published source ZIPs and research-procedure Markdown files are preserved byte for byte. The new `carnot-general/carnot_abp_complete.tex` matches the SHA-256 stated in the shared chat; its ZIP was packaged from that TeX file, and its PDF was compiled from it. The AI-assisted expositions are provided as PDF and LaTeX pairs: `carnot_abp`, `heisenberg_abp_general`, and `nonlocal_abp_standalone`. The elliptic, parabolic, and kinetic entropy-ABP resource boxes link to arXiv (v1) and the v2 exposition downloads: `kinetic_krylov_safonov.pdf` and `kinetic_ABP_v2_source.zip`. The v2 source ZIP contains `kinetic_ABP_v2.tex` and `ABP.bib`. Earlier versions remain in `assets/files/` without links from the topic pages or sitemap. The research-procedure files are published as `mathematical_research_goal.md` to match their names in the prompts. The prompt pages preserve the text, LaTeX, and literal backslash escapes from the supplied prompts. The Heisenberg entry uses a different research-procedure version, stored at `assets/files/heisenberg/mathematical_research_goal.md` with the uploaded `01-` filename prefix removed. The Pucci entry’s supplied procedure is stored at `assets/files/pucci/mathematical_research_goal.md`, renamed from `attached_research_procedure.md`. The dimension-three Pucci entry’s prompt, procedure, and original source ZIP are stored in `assets/files/pucci-d3/`.

The kinetic Pucci source material is stored in `assets/files/kinetic-pucci/`: the unchanged `prompt_kinetic_pucci.txt` and `kinetic_abp.tex`, plus `kinetic_abp.pdf` compiled from that TeX. The supplied `article.tex` and `article.pdf` are published unchanged as `assets/files/kinetic_pucci.tex` and `assets/files/kinetic_pucci.pdf` and labelled **AI-assisted exposition**. The unavailable chat is identified in text without a placeholder link.

The nonlocal source entry links to `WeNeedABP/nonlocal_kinetic_KrylovSafonov` and pins revision `c895129a1a3a4b6b44584e9148f9f3673fba10b1`, the research snapshot cited by the exposition. The supplied `article.tex` and `article.pdf` are published unchanged as `assets/files/nonlocal_kinetic_holder.tex` and `assets/files/nonlocal_kinetic_holder.pdf` and labelled **AI-assisted exposition**. The earlier extracted manuscript is retained only in Git history. New source entries use their addition date where an original research date was not supplied.

Source ZIP SHA-256 checksums:

| File | SHA-256 |
| --- | --- |
| `kinetic_holder_general_source.zip` | `0d219e420e6d5b1a55eac8f22cd9bbb1fdd8bc978f0941a7b986491921896518` |
| `elliptic_maximum_estimates_tex.zip` | `022b05692ecff0fef1a7cdc711760699a0f3503b31686ca0dc0c61aafd359966` |
| `adjoint_entropy_tex_manuscripts.zip` | `2ee2faf15d5bf621f9862dc5825c8d6d8833fafd5383186a9569c285e42d34f9` |
| `pucci-d3/complete_solution_tex.zip` | `4c04415841758eb98eb8afa506ce1abbe2d385c011a83fc68db8f280c774ba45` |
| `carnot-general/carnot_abp_complete_tex_only.zip` | `191e2cae99c156b0f25cdc50c4d11c860549288ae0827e323105623350cc4d02` |

## Updating the collection

Each subtopic can contain multiple resource boxes using `<div class="related resource-box">`. Set `data-resource-type` to `human`, `ai-assisted`, or `source`, and use the corresponding label in `<span class="related-label">`: **Human exposition** for arXiv links, **AI-assisted exposition** for PDF and LaTeX downloads, or **Source material** for one or more source links. Repeat a box when a subtopic has several expositions, keeping each exposition's title and links together. Add boxes as resources become available.

Add explanations and preparation notes under the appropriate topic page using `<section class="topic-section">`. Link to the relevant source entry. To add source material, copy an existing `<article class="entry">` in `ai.html`, give it a unique `id`, and update its content. Keep source entries ordered by date from oldest to newest, with sequential displayed source numbers and stable anchor IDs. Put supporting files in `assets/files/`. Add a separate prompt page when prompt text is available for a new AI result.

To preview locally, run `python3 -m http.server 8000` from the repository root and visit http://localhost:8000/.

## Writing mathematics

All pages load MathJax 4 from jsDelivr. Use `\( ... \)` or `$ ... $` for inline mathematics, and `\[ ... \]` or `$$ ... $$` for displayed equations in the HTML content. Escape HTML-sensitive characters, such as writing `&lt;` for `<` and `&amp;` for `&`.

The shared configuration loads before MathJax using ordered `defer` scripts. MathJax skips `pre` and `code` blocks, preserving the original prompt and downloadable source text. Formula rendering requires JavaScript and access to the MathJax CDN.
