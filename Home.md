Welcome to the KilimanjaroOncology wiki!

To install V-2.dev

This guide is for clinical testing (non-technical users).
It clones directly to the test branch:
`feature/ui-refactor-kcmc-tdd`

1. Open Terminal (Mac/Linux) or Command Prompt/PowerShell (Windows).

2. Clone the branch directly (no checkout needed):
`git clone --branch feature/ui-refactor-kcmc-tdd --single-branch https://github.com/didymo/KilimanjaroOncology.git`

3. Go into the folder:
`cd KilimanjaroOncology`

4. Create a virtual environment:
`python -m venv .venv`

5. Activate it:
- Windows (PowerShell): `.venv\Scripts\Activate.ps1`
- Windows (Command Prompt): `.venv\Scripts\activate.bat`
- Mac/Linux: `source .venv/bin/activate`

6. Install the app:
`python -m pip install --upgrade pip`
`python -m pip install -e .`

7. Run the app for testing:
`python -m kilimanjaro_oncology.main`

Notes:
- If `python` does not work, try `python3`.
- To close the environment when finished, run: `deactivate`


=========================================================================================================

To install V1.0:

git clone git@github.com:didymo/KilimanjaroOncology.git

cd KilimanjaroOncology

python -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt

cd src

python3 -m kilimanjaro_oncology.main

Alternative installation:

mkdir KilimanjaroOncology

cd KilimanjaroOncology/

python -m venv .venv

source .venv/bin/activate

pip install --upgrade pip

pip install git+https://github.com/didymo/KilimanjaroOncology.git