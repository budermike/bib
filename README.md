# bib

A central BibTeX file for all my projects. Each source is added once and is
then available in every repo that loads this one as a submodule.

## Adding to a project

```bash
git submodule add https://github.com/budermike/bib.git bib
git commit -m "Add bib submodule"
```

When cloning a project:

```bash
git clone --recurse-submodules <repo-url>
# or afterwards:
git submodule update --init
```

## Usage

**biblatex**
```latex
\addbibresource{bib/references.bib}
```

**BibTeX**
```latex
\bibliography{bib/references}
```

## Updating

Pull the latest version into a project:

```bash
git submodule update --remote bib
git commit -am "Update bib"
```

Add new entries directly inside the submodule and push:

```bash
cd bib
# edit references.bib
git commit -am "Add <key>"
git push
```

## Conventions

- Citation keys: `lastnameYearKeyword`, e.g. `chen2018neuralode`
- Entries sorted alphabetically by key
- Include a DOI or URL when available
- No duplicates: search by title or DOI before adding an entry