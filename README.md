# LMM Best

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1430283047.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872216220&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

The open-source project directory for [TokenNotIncluded](https://github.com/TokenNotIncluded), hosted at **https://lmm.best/**.

LMM Best originally means **“最好的多模态大语言模型” — the best large multimodal model**. The name expresses an aspiration; today the site introduces the organization's open-source AI infrastructure and applications.

## Preview

```sh
python3 -m http.server 8080 --directory site
```

Open http://localhost:8080/. The site is plain HTML and CSS, with no build step, JavaScript, analytics, or external runtime assets. It supports small screens, dark mode, keyboard navigation and reduced motion.

## Deploy

Serve the contents of `site/` from `/var/www/lmm.best/current`. Install `deploy/nginx.conf` in the host's Nginx configuration after reviewing its listeners and obtaining a certificate for `lmm.best` with the webroot `/var/lib/letsencrypt`. Validate with `nginx -t` before reloading. Keep the previous release directory for rollback.

For initial certificate issuance, activate only the HTTP server block, obtain the certificate, then activate the complete configuration. Never copy another hostname's certificate or private key.

Submit `https://lmm.best/sitemap.xml` to Google Search Console. The sitemap lists only the canonical homepage; linked projects maintain their own sitemaps.

## Credits and license

MIT. The organization logo is from [TokenNotIncluded/.github](https://github.com/TokenNotIncluded/.github/blob/main/assets/logo.png). Organization copy follows its [public profile](https://github.com/TokenNotIncluded/.github/blob/main/profile/README.md). Project links point to their respective websites and repositories; each project has its own license.
