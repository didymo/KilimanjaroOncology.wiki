Welcome to the KilimanjaroOncology wiki!


To install:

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