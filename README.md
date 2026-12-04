# CMPSC 105 Data Exploration - Project Setup

## Overview
In this lab, we will setup your environment for the project. 

You will be working with your project team for this lab.

## Part 1: The GitHub Workflow
In this course, our cadence for managing assignments relies on GitHub. Before we write any code, we need to set up your environment. Follow these steps:

1. **Fork the Repository:** Navigate to the provided lab repository link. In the top right corner, click the **Fork** button. This creates a personal copy of the repository under your own GitHub account.
2. **Clone the Repository:** Open your terminal in VS Code and clone your *forked* version of the repository to your local machine:
   ```bash
   git clone https://github.com/YOUR_USERNAME/cmpsc105-project.git
   ```
3. **Navigate and Open:** Open the `cmpsc105-project` folder in VS Code.

## Part 2: Setting up the Python Environment with `uv`
Before we run our analysis, we need an isolated environment to manage our dependencies. We use `uv`, an extremely fast Python package manager.

1. **Create the Virtual Environment:** In your terminal, ensure you are inside the `cmpsc105-project` directory, then run:
   ```bash
   uv venv
   ```
2. **Activate the Environment:** You must activate the environment so your terminal uses the isolated Python version.
   * On **macOS/Linux**:
     ```bash
     source .venv/bin/activate
     ```
   * On **Windows**:
     ```bash
     .venv\Scripts\activate
     ```
   If you run into an issue, try typing 
   ```bash
   uv init
   ```

3. **Install Libraries:** With the environment active, install the required library:
   ```bash
   uv add pandas
   uv add seaborn
   ```

## Part 3: Download your data
Download the data from the provided link and place it in the `cmpsc105-project` directory. Note that you should not commit the data to your repository. Instead, add the data file to your `.gitignore` file to prevent it from being tracked by Git.

Go to the `.gitignore` file and add the following line:
```
data.csv
``` 
Remember to replace `data.csv` with the actual name of your data file.`


## Part 4: Getting to Work
Create an `analysis.ipynb` notebook file to begin your analysis.

## Note: Keeping track of your work
As you work on your analysis, it's important to keep track of your changes. Use GitHub to manage your work. In VS Code, you can use the Source Control panel to stage, commit, and push your changes to your forked repository.


## Final report and reproducibility

Read [findings.md](findings.md) for the final results, seven figures, reflection, and team contributions. [analysis.ipynb](analysis.ipynb) contains the full analysis; [proposal.md](proposal.md) preserves the original questions and plan.

To reproduce the final report from the repository directory:

1. Obtain the instructor-provided dataset through the [course project materials](https://allegheny-college-cmpsc-105-fall-2026.github.io/project/). Place it beside `analysis.ipynb` with the exact filename `engineering_trends.csv`. Keep it out of Git, as specified in the assignment.
2. Create the tested Python environment and install the dependencies:

   ```bash
   uv venv --python 3.12
   uv pip install -r requirements.txt
   ```

3. Open `analysis.ipynb` in VS Code with its Python and Jupyter extensions. Select this project's `.venv` Python kernel, restart it, and run all cells from the top. All cells depend on the initial data-loading and cleaning steps.
4. The notebook creates `figures/` and exports all seven PNGs used by `findings.md`. Save the notebook after execution. Commit the notebook, report, and figures together; the raw CSV remains local.

The final verification executed all 35 populated code cells in order in a fresh Python 3.12.16 process. It reproduced the reported primary and sensitivity-test results and independently checked both original-question cohorts against CSV records. `requirements.txt` records the package versions used for this verification.

The dataset used has 30,903 rows and 212 columns. Its SHA-256 is `ad520b4d5d71f240141e63f0d6f81a3b1898cbdc69efe9ea985496533b15fc2c`.
