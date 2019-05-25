# Welcome to the backend wiki!

Here is the documentation for the RestAPI.

## Installation

* download the executeable and the data.zip
* unzip the data.zip
* if you want to use https, put your certificate ans key in the configs folder
* if you don't want encryption disable it in the main configuration ("encryption":false)
* edit the rest of the configuration (Port, Certname, Keyname)
* Now just run the executeable

## API

You have to transmit the EAN and the countrycode of the users coutry.
The Data has to be json.
Example: `{
	"code":"4000521012847",
	"origin":"de"
}`
Make a PUT request on _your.api.domain_/getProduct.

As a response you get a giant JSON Object with all information.