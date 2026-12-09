# ron-herens.github.io
Ron Herens remembrance website

### [Link to site](https://ron-herens.github.io)

Built with [Zola](https://www.getzola.org/) (0.23.6) and Bootstrap 6. Pushing to `main` deploys via
GitHub Actions (repo Settings → Pages → Source: **GitHub Actions**).

```sh
zola serve   # http://127.0.0.1:1111
```

## Where things live

| Page | Content | Template |
| --- | --- | --- |
| Home | `content/_index.md` | `templates/index.html` |
| About | `content/about/index.md` | `templates/page.html` |
| Timeline | `content/timeline/index.md` (`[[extra.events]]`) | `templates/timeline.html` |
| Gallery | `content/gallery/index.md` (`[[extra.photos]]`) | `templates/gallery.html` |
| Quotes | `content/quotes/index.md` (`[[extra.groups]]`) | `templates/quotes.html` |
| Marietta FD / LAFD | `content/marietta-fire/`, `content/lafd/` | `templates/department.html` |

Photos go in `static/images/` and are referenced as `/images/...`. Anything without a photo yet
shows `static/images/placeholder.svg`.
