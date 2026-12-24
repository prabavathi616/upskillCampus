# upskillCampus
Data Science and Machine Learning Internship Project

[`iris_classification.py`](iris_classification.py) trains a random forest to
identify iris species from flower measurements. The Iris dataset comes with
scikit-learn, so you don't need to download a CSV.

## Make your first contribution

### 1. Get your own copy

Open [upskillCampus](https://github.com/prabavathi616/upskillCampus) and click
**Fork**, then **Create fork**. A fork is your copy of the project on GitHub.
[See GitHub's screenshots of the fork steps](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo).

With Git and Python installed, open a terminal. Replace `YOUR-USERNAME` with
your GitHub username. The last command creates a branch for your changes.

```sh
git clone https://github.com/YOUR-USERNAME/upskillCampus.git
cd upskillCampus
git switch -c my-first-change
```

### 2. Run the classifier before editing

Create a virtual environment to keep this project's packages separate.
Choose the commands for your system.

**Windows PowerShell** (using Python 3.13)

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS or Linux**

```sh
python3 -m venv .venv
source .venv/bin/activate
```

In the same terminal, run these commands on either system.

```sh
python -m pip install scikit-learn
python iris_classification.py
```

You should see a line like `Accuracy: 1.0`. This means the model correctly
classified all 30 flowers in the test set on that run. The score can vary
because the random forest uses randomness during training.

### 3. Make and check one change

For example, try showing how many flowers the model was tested on.
Add this line after the accuracy output in `iris_classification.py`.

```python
print("Test samples:", len(y_test))
```

Save the file and run `python iris_classification.py` again. You should now
see `Test samples: 30` below the accuracy. The script sets aside 20% of the
150 flowers for testing.

### 4. Share your change

Review the lines shown by `git diff` before committing. These commands are
for the example above. If you changed another file, use its name and describe
your own change. Keep the `.venv` folder on your computer.

```sh
git diff
git add iris_classification.py
git commit -m "Show the number of flowers in the test set"
git push -u origin my-first-change
```

Open your fork on GitHub and click **Compare & pull request**. Check that
the base is `prabavathi616/upskillCampus` on `main` and the source is
`my-first-change` on your fork. Describe what you changed and what you saw
when you ran the script, then click **Create pull request**.
