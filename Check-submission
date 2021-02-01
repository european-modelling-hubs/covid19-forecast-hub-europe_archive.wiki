# Checking your submission
Each pull request to our repository triggers an automated validation of the formatting requirements for forecast files in the `data-processed` file. These are implemented in the script `code/validation/test-formatting.py`.

We check each element listed in the [forecast format](./Forecast-format) guide. You can also run these checks locally before submitting using Python.


### Local checks with Python

1. Clone the repository with:
```
git clone https://github.com/epiforecasts/covid19-forecast-hub-europe.git`
```

2. Add your files to `data-processed/<TeamName>-<ModelName>`

3. Run these commands for one-time setup:
```
pip install pandas pymmwr click requests urllib3 selenium webdriver-manager python-dateutil pyyaml numpy
pip install git+https://github.com/reichlab/zoltpy/
```
4. Check files:
- Set working directory to the repository
- Validate with:
```
python code/validation/test-formatting.py <folder name>
```
where `folder name` is your team directory (`team-model`).

This will check all files in your subfolder of `data-processed`. If you provide no folder name, all folders will be checked.
