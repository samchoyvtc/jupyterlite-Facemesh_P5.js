# p5.js FaceMesh

A JupyterLite site for a FaceMesh taster class. The lesson notebook is in Traditional Chinese.

Live site (after a push to `main`):

**https://samchoyvtc.github.io/jupyterlite-Facemesh_P5.js/**

## Class shape

Students open `facemesh.ipynb` and move from top to bottom.

| Part | What students do |
| --- | --- |
| 1. 學習目標 | Read the two aims |
| 2. 所需工具 | Check the webcam, browser, and this notebook |
| 3. FaceMesh 簡介 | Read how the 468-point mesh works |
| 4. p5.js 基本程式 | Learn `setup`, `draw`, coordinates, and `text` |
| 5. 短練習 | Build a 400×400 canvas and draw a flower |
| 6. 建立 FaceMesh | Fill in the model, the callback, and the face drawings |

The camera stream and the face model stay in the browser.

## What is in the site

- [content/facemesh.ipynb](content/facemesh.ipynb) — the lesson

Lesson code avoids backticks. The p5 kernel replays cells inside a template string, so a backtick in a cell breaks the sketch. The notebook uses `var` so a cell can be run again after a student edits it.

## Deploy

GitHub Actions builds this folder with JupyterLite and publishes `dist/` to GitHub Pages on every push to `main`. Pages must use **GitHub Actions** as the source.

```bash
python -m pip install -r requirements.txt
jupyter lite build --contents content --output-dir dist
```
