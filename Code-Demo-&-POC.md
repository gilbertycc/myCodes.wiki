
### Overview of the Repo


This Github repository contains a personal code demo created for proof-of-concept purposes. It is intended for personal use and reference only. Please note that any use of this code for commercial purposes is strictly prohibited.

The directory structure of the repo includes three main folders:

* "Data_Analysis" contains POC scripts related to ML and data analysis (Parameters are for testing purpose only, not for production.)
* "Dice_App" includes a small Python GUI Dice app
* "Light_App" contains some personal use small apps. 
* "Market_Analysis_App" is a Demo app of stock scan by chosen signals with the analyst style view. 

#### Sample of the screenshot

### Demo Analysis Report Generate by the "Market_Analysis_App"
[https://gilbertycc.github.io/myCodes/](https://gilbertycc.github.io/myCodes/)

[https://gilbertycc.github.io/myCodes/snp500_top100_treemap.png](https://gilbertycc.github.io/myCodes/snp500_top100_treemap.png)

This is a Python application that analyzes stocks from the S&P500 stock list and generates an analysis report in HTML format.

### Required Libraries
The following libraries are required to run the application:

`pip install yfinance pandas numpy matplotlib ipython yfinance`
* datetime
* timedelta
* yfinance
* pandas
* numpy
* matplotlib.pyplot
* io.StringIO
* io.BytesIO
* base64.b64encode
* IPython.core.display.HTML (ipython==7.16.1)
* torch
* torchsummary
* scikit-learn


### Usage
1. Clone the repository to your local machine.
2. Open the command line or terminal and navigate to the project directory.
3. Run the main.py script using the command python main.py.
4. Follow the instructions provided by the application to analyze the S&P500 stocks and generate an analysis report.

### Functionality of the App
#### The Market Analysis App has the following functionality:

Scans the S&P500 stock list with a specified model and shortlists the stocks at end of day (EOD).
Generates an analysis report in HTML format that provides detailed information on the shortlisted stocks.
The analysis report includes the following information for each stock:

### Schedule Job by YAML 
1. In the Github page for the Market_Analysis_App repository.
1. Locate the YAML file named "Generate Stock Report and Deploy" in the repository. This YAML file is responsible for generating the analyst report and deploying it.
1. The YAML file where the schedule is defined. This will be in the format "schedule: cron [timing]"
1. The scheduled YAML pipeline will automatically trigger the Market_Analysis_App to generate an analyst report from Monday to Friday daily, according to the specified timing. The generated report will be automatically deployed to Demo Report Link: https://gilbertycc.github.io/myCodes/


***

### Disclaimer 

The data analysis and machine learning stock price analysis tool provided in this Github repository are for informational and educational purposes only. The tool does not constitute financial advice, nor should it be relied upon as a substitute for professional financial advice.

The data and predictions provided by the tool may not be accurate, complete, or up-to-date. We do not guarantee the accuracy, timeliness, completeness, or usefulness of any information provided by the tool.

We are not responsible for any ``losses or damages that may arise from the use of this tool or reliance on any information provided by the tool.

Users of the tool should conduct their own research and seek professional financial advice before making any investment decisions. By using this tool, you acknowledge and agree to the terms of this disclaimer.