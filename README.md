# Mneme lab website

Built with the [Greene Lab website template](https://github.com/greenelab/lab-website-template) ([documentation](https://greene-lab.gitbook.io/lab-website-template-docs)), under the licence in `LICENSE.md`.

Visit **[judithpeters.github.io/mnemelab](https://judithpeters.github.io/mnemelab)**

## Where to edit

| What | File |
| :-- | :-- |
| Lab name, affiliation, footer links, draft banner | `_config.yaml` |
| Home, research, teaching and contact text | `index.md`, `research/index.md`, `teaching/index.md`, `contact/index.md` |
| People (one file each) | `_members/` |
| Key publications by DOI or PubMed ID | `_data/sources.yaml` |
| Bold names, shortened author lists and shared first authors | `_data/authors.yaml` |
| Optional: import everything from an ORCID record | `_data/orcid.yaml` |
| Colours and fonts | `_styles/-theme.scss` |

Text in `[square brackets]` is a placeholder. Find what is left with:

    grep -rnE "\[[A-Z][^]]*\]([^(]|$)" --include=*.md --include=*.yaml . | grep -v LICENSE

`_data/citations.yaml` is generated; do not edit it.
`google650b1d91e018154b.html` proves ownership to Google Search Console; keep it.
`images/background.jpg` and `images/share.jpg` use the photo [Constructive interference](https://commons.wikimedia.org/wiki/File:Constructive_interference.jpg) by Scott Robinson, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), recoloured and cropped. Keep the credit in the footer (`_includes/footer.html`) while you use it.
The other artwork in `images/` is simulated, not data, except `theme-7t.jpg`, which shows open 7T data ([10.5281/zenodo.7858666](https://doi.org/10.5281/zenodo.7858666), sub-02).

## Preview locally

    bundle install
    bundle exec jekyll serve

## First deployment

The template's `first-time-setup` workflow is removed because it would overwrite the edited title and home page. Instead:

1. Push this repository to `main`. The citation and build jobs do not complete before step 4.
2. In Settings, Actions, General, allow workflows read and write permissions and pull request creation.
3. Create an empty `gh-pages` branch, then select it in Settings, Pages (deploy from a branch, root folder):

        git switch --orphan gh-pages
        touch .nojekyll && git add .nojekyll
        git commit -m "Create Pages branch" && git push origin gh-pages
        git switch main

4. In Actions, run the `on-push` workflow by hand.

After that, each push to `main` rebuilds the site. A weekly job opens a pull request when it finds new publications.
