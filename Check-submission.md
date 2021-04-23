Each pull request to our repository triggers an automated validation of the formatting requirements for forecast files in the `data-processed` file. We check each element listed in the [forecast format](./Forecast-format) guide. 

These are implemented in the `validation` submodule, which is referenced to a separate [repository](https://github.com/epiforecasts/covid19-forecast-hub-europe-validations). 

### Running validation checks

Checks can be run locally using Python. 

##### Set up the files to be checked locally:

1. Clone the hub github repository, including the validation submodule
```
git clone covid19-forecast-hub-europe --recurse-submodules
```

2. Add your un-validated files to the folder `validation/forecasts`

##### Then in the terminal:

3. Set the working directory as the validation submodule folder in the repository
```
cd covid19-forecast-hub-europe\validation
```

4. Install the python packages needed to run the checks (skip this if you have run this step any time previously)
```
pip install -r requirements.txt
```

5. Run checks. Validation results or error messages will be printed to the terminal
```
python main.py
```