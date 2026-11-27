# richorama.github.io

[![Gitter](https://badges.gitter.im/richorama-chat/Lobby.svg)](https://gitter.im/richorama-chat/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

Install the GitHub Pages dependencies and build the site with:

```shell
bundle install
bundle exec jekyll build
ruby scripts/generate-agent-content.rb _site
```

## Agent-readable content

`_posts` is the single source of truth. The Pages workflow builds the site and
then generates Markdown copies, `agents.md`, and `llms.txt` directly into the
deployment artifact. Generated agent content is never committed.