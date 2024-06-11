This project uses git submodules to include the wiki, so the correct way to clone it locally is:

```bash
git clone --recursive git@github.com:uhop/list-toolkit.git
cd list-toolkit
```

For older versions of `git` or if you forget to use `--recursive` above:

```bash
git clone git@github.com:uhop/node-re2.git
cd node-re2
git submodule update --init --recursive
```