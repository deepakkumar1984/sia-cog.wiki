Lets take an example of [housing price regression](https://www.kaggle.com/c/house-prices-advanced-regression-techniques) from kaggle. 
Please download the train and test dataset and we will use this example to setup deeplearing model, train and then predict with the test data.

## Create a new service

curl -H "Content-Type: application/json" -X POST -d '{
  "name": "Housing regression test",
  "servicename": "housing",
  "regression":  true
}' http://localhost:5555/api/srv/create


