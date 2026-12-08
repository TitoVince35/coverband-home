# coverband-home

Coverband's homepage on `https://coverband.fr`, served by GitHub Pages. `index.html` is a basic homepage (English, or French when the browser asks for it) linking to the beta app, `https://beta.coverband.fr`. `404.html` sends every other path to the app, keeping the path and query, so old links keep working.

Serving it here keeps bots off the app's serverless container, which used to answer the bare domain itself ([TitoVince35/coverband#367](https://github.com/TitoVince35/coverband/issues/367)). The DNS records live in the app repo's `infra/container.tf`.
