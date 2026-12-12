# Quick start

Clone ClosureImpact and start the local container preview. The [v1.1.0 release](https://github.com/ahmershahdev/closureimpact/releases/tag/v1.1.0) also has a source archive and the generated static site.

```sh
git clone https://github.com/ahmershahdev/closureimpact.git
cd closureimpact
docker compose up --build -d --wait
```

- [Local portfolio](http://127.0.0.1:8080/)
- [Research report](http://127.0.0.1:8080/report/)
- [Interactive explorer](http://127.0.0.1:8080/explorer/)

Select a closure, choose an estimator, and download the result table. The PSX case accepts an
authorized CSV or gzip-compressed CSV. The [benchmark guide](https://github.com/ahmershahdev/closureimpact/blob/main/docs/benchmark.md)
explains how to generate repeatable synthetic datasets and score a separate estimator.

The [README](https://github.com/ahmershahdev/closureimpact#build-and-preview-the-portfolio) also has the direct Python commands.
