# website

Hugo source for the public site and LaTeX source for its CV. Caddy in the bootc-sealed-VM image serves the built tree.

The primary copy is the CodeCommit repository that the [bootc-sealed-VM](https://github.com/varuniyer/bootc-sealed-VM) stack creates, and this GitHub repository mirrors it. Each bootc-sealed-VM build clones `main` from CodeCommit and builds it in that repository's `site-compile` stage, which renders the Hugo site, precompresses its frontend code with gzip and Brotli, and compiles `cv/CV.tex` into `CV.pdf`. A push to `main` in CodeCommit starts a build, and the VM applies the new image at its next hourly update.

## Files

- `hugo.toml`, `assets/`, `content/`, `data/`, `layouts/`, `static/`: Hugo source, including the `404.html` page Caddy serves for unknown paths. `data/publications.yaml` lists publications by ACL Anthology ID, and each build fetches their MODS documents from the Anthology.
- `cv/CV.tex`: LaTeX source of `CV.pdf`, compiled with the author name, contact links, education, experience, and publication list that the Hugo build generates.

To preview the pages locally, run `hugo server`.
