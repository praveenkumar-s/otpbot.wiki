# Integration of Python-Utils to your project:

	The python-utils repo contains the testing framework and assertion libraries required for Bugbin. Projects can add this repository as a sub-module to thier parent repository for their tests to integrate with Bugbin.

## 	Set-up Instructions:
		- Set the working directory to be the root of your project
		- Add python-utils as a submodule to the root of your project: `git submodule add git@github.com:RealImage/python-utils.git Utils`
		- Install dependencies by using `pip install -r Utils\requirements.txt`
		- Add tests to your Test directory in YAML format

## 	YAML Format Test case preparation: 
		- The following parameters are required for creating a test case document in YAML format:


				`title: <Title of your Test Case>				`
				`scenarioId: <Scenario ID created in Bugbin UI>`
				`category: <Positive / Negative >`
				`type: <Type of Test case>`
				`executionType: Automated`
				`priority: <Test case priority>`
				`executionCommand: <Execution command for the test runner (Bugbin) for execution of this test case>`
 				`preconditions: <Test case pre-conditions>`
				`steps:`
				`- action: <Method to call>`
				  `number: 1`
				  `description: <Description of the action>`
				  `expectedResult: <Expected result of the action>`
				  `input: <Input keyword parameters for the action method>`
				  `expectedOutput: <Output keyword parameters for the action method>`

	## Usage:
		- RunTest.py file can be used for running your tests in local environment. 
		- Set your working directory to the root of your project and use: `python Utils\RunTest.py -d <Directory containing Test cases>` or `ptyhon Utils\RunTest.py -f <Test case File>` 
		- PostTcToBugbin.py file can be used for uploading your tests to Bugbin.
		- use: `python Utils\PostTcToBugbin.py -d <Test directory> -p <Product identification>` or `python Utils\PostTcToBugbin.py -f <Test file> -p <Product identification>`f <Test file> -p <Product identification>`