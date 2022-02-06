```
rm -rf docs/* && rm -rf docsrc/pages/api && rm -rf docsrc/_build && sphinx-apidoc -o docsrc/pages/api xplogger && cd docsrc && make html && cd .. && cp -r docsrc/_build/html/* docs/
```

* `rm -rf docs/*`
* `rm -rf docsrc/pages/api`
* `rm -rf docsrc/_build`
* `sphinx-apidoc -o docsrc/pages/api ml_logger`
* `cd docsrc`
* `make html`
* `cd ..`
* `cp -r docsrc/_build/html/* docs/`