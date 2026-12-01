# hexo-theme-minima (xv1rcn fork)

Personal fork of [adisaktijrs/hexo-theme-minima](https://github.com/adisaktijrs/hexo-theme-minima), trimmed into a single-page profile theme for [xv1r.cn](https://xv1r.cn/).

## Changes from upstream

- Layout rewritten for a single page: no post list, menu, footer, dark-mode toggle, nanobar, search or pagination.
- Removed `post`, `archive` and `tag` layouts; removed comments, analytics and footer partials.
- Removed bundled JS (`nanobar`, `pic`, `search`), self-hosted fonts, images and Prism CSS.
- `custom.css`: local `@font-face` replaced by a Google Fonts import (DM Serif Display, Inter, Noto Sans SC); dark-mode rules removed.
- Custom favicon (`source/img/favicon.png`).
- `normalize.css` and `skeleton.css` remain byte-identical to upstream.

## Config

Theme defaults live in `_config.yml` (`title`, `desc`, `favicon`, `tcolor`). The site can override them with `_config.minima.yml` at its root (Hexo `_config.[theme].yml`).

## License

Upstream MIT license retained; see [LICENSE](LICENSE).
