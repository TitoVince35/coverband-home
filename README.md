# coverband-redirect

Serves `https://coverband.fr` on GitHub Pages and sends visitors to `https://beta.coverband.fr`, keeping the path and query: `index.html` for `/`, `404.html` for every other path.

It keeps bots off the app's serverless container, which used to answer the bare domain itself ([TitoVince35/coverband#367](https://github.com/TitoVince35/coverband/issues/367)). The DNS records live in the app repo's `infra/container.tf`.
