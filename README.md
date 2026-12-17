# Gitarrstämmare

Tune an acoustic guitar in standard tuning, E A D G B E, with the microphone of
a phone or a computer. The page hears which string you pluck and shows on the
headstock which tuning peg to turn, and which way. The page is in Swedish.

**On the web:** <https://kvotab.se/gitarr.html>

This repository holds Gitarrstämmare on its own: the page `gitarr.html` and its
folder `gitarr/`, with the files of the site that they use, at the same paths
as in [kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io),
the site's own repository. It is made from there by a script, so changes and
issues go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/gitarr.html>.
[gitarr/README.md](gitarr/README.md) says more: what is in the folder, and how
to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
