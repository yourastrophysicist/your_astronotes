---
title: "Jupyter sees only the folder it is launched from, and the matplotlib backends"
type: zettel
created: 2026-10-14
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - jupyter
  - conda
  - matplotlib
  - setup
---

# Jupyter sees only the folder it is launched from, and the matplotlib backends

> *Activate the environment, move to the folder that contains the data, then launch Jupyter. Everything above that folder is invisible to the notebook.*

---

## Start of every lab session
```bash
conda activate astrolab2      # the prompt changes from (base) to (astrolab2)
cd ~/TASTE_analysis           # the folder with the data, or one above it
jupyter lab                   # or jupyter notebook
```
- The environment is activated in **every new terminal**.
- If the prompt shows no `(base)`, conda was not initialised. Run `source ~/.bashrc`. The commands that initialise conda sit at the end of `.bashrc`, which runs at every new terminal. If that fails, `conda init` writes them there.
- The lab computers are cranky and sometimes miss this setup, so this check comes first.

## The launch folder
- Jupyter can open files in the launch folder and below it, never above it or in folders next to it.
- Folder B inside folder A, Jupyter launched from B, the files of A are out of reach. Launched from Downloads, the data in TASTE_analysis are out of reach.
- The fix is to stop Jupyter (Ctrl+C a few times in the terminal), `cd` to the right folder and launch again.
- Paths in the notebook start from the launch folder.

## Requirements file
When packages are missing, install the pinned versions from the course file (on Moodle, right click and *Save link as* to get the text file).
```bash
pip install -r astrolab2_requirements.txt
```
The file fixes the version of every package (numpy, astropy and the rest), so that everyone runs the same code. Some packages gave errors on 14 October, and a corrected file will be uploaded.

## Matplotlib backends
| magic | where | gives |
| :--- | :--- | :--- |
| `%matplotlib inline` | everywhere | static images under the cell |
| `%matplotlib notebook` | classic Jupyter notebook | interactive figure |
| `%matplotlib widget` | JupyterLab | interactive figure (needs the ipympl package) |

If the interactive figure does not appear, comment out the magic, use `inline`, and **restart the kernel**. A backend change needs a fresh kernel to take effect.

## Unzipping the data
```bash
mkdir ~/TASTE_analysis
mv ~/Downloads/*.zip ~/TASTE_analysis/
cd ~/TASTE_analysis
unzip bias-<tab>        # Tab completes the file name
```
Each zip (bias, flat, science) unpacks to its own folder.

---

## Wikipedia definitions

- **Project Jupyter**. A project that develops open tools for interactive computing, including the notebook and JupyterLab. ([Wikipedia](https://en.wikipedia.org/wiki/Project_Jupyter))
- **Conda**. An open source package and environment manager. ([Wikipedia](https://en.wikipedia.org/wiki/Conda_(package_manager)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-14 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, p. 4 and Lesson 01 - Linux and Python Introduction.pdf
- [[The conda environment]]
- [[Lesson 01 - Linux Environment and Scientific Python Setup]]
- [[Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes]]
