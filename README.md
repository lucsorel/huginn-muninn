Gather curated news and share them in a searchable fashion

# Install and run


## Architecture

## Why the names?

Huginn and Muninn are the 2 crows collecting intelligence for Odin (see https://en.wikipedia.org/wiki/Huginn_and_Muninn).
In this project:

- `huginn` ("thought") is the module collecting and storing news items
- `muninn` ("memory") is the module exposing these news in a searchable fashion

## Technical choices

- `huginn`:
  - a django backoffice
  - storing news in a sqlite database file / in markdown files ready to be processed by a static site generator (like pelican)
  - plugins
    - update the static site (exports news items to markdown files)
    - push notifications to slack
- `muninn`:
  - a static HTML website exposing the news items
  - using a client-side search engine (like https://github.com/tinysearch/tinysearch)

### Huginn

Domain:
- `tag`:
  - `id`: system unique id, for reference in the news items
  - `name`: text
  - `start_id` and `end_id`: implement the nested set pattern (see https://en.wikipedia.org/wiki/Nested_set_model)
- `news_item`:
  - `id`: system unique id
  - `text`: human readable content, markdown without HTML entities
  - `publication_dt`: UTC datetime
  - `tags`: set of tag ids

#### Tags

- langages
  - Python
  - rust
  - js
  - TypeScript
  - C++
  - OCaml
  - HTML

- outil
  - CLI
    - cycledevie
      - uv
      - pip
      - pipx
      - pdm
      - hatch
  - framework
  - saas
  - bibliothèque

- écosystème
  - organisation
    - PSF
    - PyPI
    - AFPy
  - conférence
    - PythonRennes
    - BreizhCamp
    - Devoxx

- tutoriel
  - vidéo
  - pattern
  - env
  - pratiques
    - devops
    - cybersécurité
    - cve
    - devsecops
    - ci
    - cd
    - cicd
    - supplychain
    - test
    - conteneur
      - Docker

- application
  - terminal
  - web
  - api
  - serveur

- IDE
  - vsCode
  - codium
  - PyCharm
  - Spyder

- data
  - datascience
  - MachineLearning
  - dataviz
  - notebook
    - jupyter
    - marimo
  - IA
  - IAGen
