# p5.js FaceMesh

A JupyterLite site for a FaceMesh taster class. The lesson notebooks are in Traditional Chinese.

Live site (after a push to `main`):

**https://samchoyvtc.github.io/jupyterlite-Facemesh_P5.js/**

## Class shape

Students open the notebooks in order. Each notebook has its own sketch.

| Notebook | What students do |
| --- | --- |
| [01-p5-basics.ipynb](content/01-p5-basics.ipynb) | Learn `setup`, `draw`, variables, arrays, loops, and `text`, then draw flowers |
| [02-facemesh.ipynb](content/02-facemesh.ipynb) | Read how FaceMesh works, then fill in the camera sketch |
| [03-facemesh-complete.ipynb](content/03-facemesh-complete.ipynb) | Run the finished camera sketch, with no lesson text |

The camera stream and the face model stay in the browser.

## What is in the site

- [content/01-p5-basics.ipynb](content/01-p5-basics.ipynb) — p5.js basics and the flower exercise
- [content/02-facemesh.ipynb](content/02-facemesh.ipynb) — the FaceMesh lesson
- [content/03-facemesh-complete.ipynb](content/03-facemesh-complete.ipynb) — the finished FaceMesh sketch, for students to run and compare

Lesson code avoids backticks. The p5 kernel replays cells inside a template string, so a backtick in a cell breaks the sketch. The notebooks use `var` so a cell can be run again after a student edits it.

## Deploy

GitHub Actions builds this folder with JupyterLite and publishes `dist/` to GitHub Pages on every push to `main`. Pages must use **GitHub Actions** as the source.

```bash
python -m pip install -r requirements.txt
jupyter lite build --contents content --output-dir dist
```
