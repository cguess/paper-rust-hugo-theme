# Try and Guess: a Hugo theme

A command-line flavored theme for plain-language tech explainers. Built from the Try and Guess design system.

- Shell prompt as the wordmark (`guess@tryandguess:~/posts$▍`), with the path following the page you're on
- Posts listed like `ls -l`: permissions, date, reading time, file name
- Code windows with a title bar; `console` blocks color the `$` prompt and dim the output
- "What you heard" pull quote, "Questions to ask" Q1/Q2 box, TL;DR box
- GitHub-style alerts render as callouts: `[!NOTE]` → `# note`, `[!TIP]` → `$ tip`, `[!WARNING]` → `! heads up`, `[!IMPORTANT]` → `TL;DR(1)`
- System fonts only. No JavaScript except an optional 15-line copy button.

## Install

```console
$ cd your-site
$ unzip tryandguess-theme.zip -d themes/
```

In `hugo.toml`:

```toml
theme = 'tryandguess'

[params]
  author = 'Christopher Guess'
  description = 'Plain-language explainers on AI, data and security.'
  mainSections = ['posts']
  scheme = 'rust'      # 'rust' (one rust accent) or 'ansi' (green prompt, blue links, magenta labels)
  mode = 'light'       # 'light', 'dark' or 'auto'
  copyButtons = true   # false for a site with zero JavaScript
  [params.prompt]
    user = 'guess'
    host = 'tryandguess'
  [params.intro]       # optional, top of the home page
    title = 'Tech, explained for the people who have to write about it.'
    text = 'Plain-language explainers for reporters and editors.'
  [params.subscribe]   # optional; defaults to the RSS feed
    # url = 'https://buttondown.com/you'
    # label = 'subscribe ↵'
    # hide = true

[[menu.main]]
  name = 'Blog'
  url = '/posts/'
  weight = 10
```

Needs Hugo 0.140 or newer (extended not required). `exampleSite/` is a working site: `hugo server -s themes/tryandguess/exampleSite --themesDir ../..`

## Writing a post

`hugo new content posts/what-is-x.md` uses `archetypes/posts.md`, which has the four explainer headings. The styling keys off two of them:

- The blockquote right under `## What you heard` becomes the pull quote. A second paragraph in it is the source line.
- The list right under `## Questions to ask` becomes the numbered Q1, Q2 box.

Front matter: `summary` is the deck under the title and the excerpt on the home page; `tldr = ['…', '…']` adds a TL;DR box.

## Changing colors

All colors are CSS variables in `assets/css/schemes.css`. Copy that file to your site's `assets/css/schemes.css` to override it. Each scheme sets three accent roles: `--prompt`, `--link`, `--label`.
