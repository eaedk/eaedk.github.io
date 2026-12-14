---
title: Compete on Zindi from your terminal
description: Why I rewrote the zindi package, what it does now, and how one API description serves Python, the command line, R, JavaScript and Rust.
date: 2026-12-14 08:00:00 +0000
tags: [open source, zindi, python]
---
[Zindi](https://zindi.world) is where many African data scientists, me included, learned by competing. As Country Ambassador for Senegal and as a teacher, I kept seeing the same friction: people spend their first hour clicking through a website to join a competition, download a zip file and upload a CSV, instead of working on the data. In a notebook on Colab it is even worse, because the files then have to travel from the browser to the notebook.

The [zindi package](https://github.com/eaedk/zindi-package) removes that hour. Version 1.0 is a rewrite of the small Python helper I first published, and it now covers everything a competitor does.

## The whole loop, in a few commands

```bash
pip install zindi

zindi login                                  # once; your token is saved, never your password
zindi competitions                           # what is open right now?
zindi use Crop-Yield-Forecast-Challenge      # remember it for this project folder
zindi join                                   # accept the rules
zindi download                               # data lands in ./data
zindi submit submission.csv -m "lgbm v1" --wait   # upload and print the score
zindi leaderboard                            # your row is highlighted
```

The same from Python, which is what most people use in notebooks:

```python
import zindi

client = zindi.Client()                      # finds your credentials by itself
comp = client.competition("Crop-Yield-Forecast-Challenge")
comp.join()
comp.download("data")
sub = comp.submit("submission.csv", comment="lgbm v1", wait=True)
print(sub.public_score, client.rank(comp.id))
```

In Jupyter, Colab or Kaggle, results render as tables, and `zindi.explore()` opens a point-and-click explorer for those who prefer not to type.

## Decisions that mattered

**Log in once, everywhere.** Credentials are looked up in a fixed order: passed in code, environment variables, Colab or Kaggle secrets, the file saved by `zindi login`, then a prompt. Students rarely have to think about it, and a token never ends up pasted in a shared notebook.

**Be polite with the platform.** Downloads resume and are size-checked, failed calls are retried with backoff, and no password is stored. A tool used by hundreds of people during a hackathon must not look like an attack.

**One description, several languages.** The repository holds one API description and one set of test fixtures. The Python library with the command line, and the clients for JavaScript, R and Rust all follow that description and are tested against the same fixtures. When Zindi changes something, it is fixed in one place first. Any other language can drive the command line, which speaks JSON.

**Data you can use.** Every result is a typed object that converts to a pandas DataFrame, and keeps the raw response so nothing is hidden.

## Try it, and tell me what breaks

The package is free and open source under the MIT licence. Documentation is at [zindi.readthedocs.io](https://zindi.readthedocs.io/en/latest/), and there is a [Colab notebook](https://colab.research.google.com/github/eaedk/zindi-package/blob/main/examples/quickstart.ipynb) to try it without installing anything. Bug reports and pull requests are welcome, whatever your level.
