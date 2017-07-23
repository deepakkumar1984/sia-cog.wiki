Lets take an example of [housing price regression](https://www.kaggle.com/c/house-prices-advanced-regression-techniques) from kaggle. 
Please download the train and test dataset and we will use this example to setup deeplearing model, train and then predict with the test data.

## Create a new service

curl -H "Content-Type: application/json" -X POST -d '{
  "name": "Housing regression test",
  "servicename": "housing",
  "regression":  true
}' http://localhost:5555/api/srv/create

## Upload data files
curl -i -X POST -H "Content-Type: multipart/form-data" -F "data=@/home/bdk/data/train.csv" http://localhost:5555/api/srv/upload/housing

## Update existing service details
curl -H "Content-Type: application/json" -X POST -d '{
  "name": "Housing regression example",
  "servicename": "housing",
  "regression":  true
}' http://localhost:5555/api/srv/update/housing


