Juno
=====

### Requirements

    python 3.7

### Input json

    pip install -r requirements.txt
    start python app.py
    

# API's
## CREATE ADMIN

### Postman testing URL
    Post
    http://127.0.0.1:5000/api/awsaccount/loadawsaccount

### Input json


    {
     "username": "test7",

     "mail": "test7@g.com",

     "pwd":"welcome"

    "orgname":"abc1 india"
    }

## Onboard AWS account

### Postman testing URL 
    Post
    http://127.0.0.1:5000/api/awsaccount/loadawsaccount

### Input json

    {
     "account_id": "xxxxxxx",

    "role_name": "xxxxxxx",

    "external_Id":"xxxxx",

    "userid":26,

    "account_name":"testaws"

    }

## Onboard AZURE account

### Postman testing URL
    Post
    api/azureaccount/loadazureaccount 

### Input json

    {
     "subscription_id": "subtest5",

    "tenant_id": "tenant5",

    "client_Id":"client5",

     "secret":"sec5",

    "userid":26,

    "accountname":"testazureacc5"
    }

## To check Organization name 

### Postman testing URL
    Post
    api/Organization/checkorgnameexist 

### Input json

    {
        "orgname":"abc1 india"
    }

## To get Organization Details 

### Postman testing URL
    Post
    Organization/getorgdetails 

### Input json

    {
        “orgid”:5,
        “userid”:28
    }

## To Edit Organization

### Postman testing URL
    Post
    /api/Organization/editorg 

### Input json

    {
     "name": "orgtest05",
     "website": "orgtest05.com",
     "mailid":"support@orgtest005.com",
     "userid":26,
     "orgid":5
    }

## To Create Organization

### Postman testing URL
    Post
    /api/Organization/createorg 

### Input json

    {
     "name": "orgtest04",
    "website": "orgtest04.com",
    "mailid":"support@orgtest04.com",
    "userid":26
    }

## To get Accounts List

### Postman testing URL
    Post
    api/Organization/getcloudaccounts
### Input json

    {
    "userid":26
    }

## To get Accounts List

### Postman testing URL
    Post
    http://127.0.0.1:5000/api/awsaccount/getawsbuckets
### Input json

    {
    "userid":26
    }

# Deployment

    cd juno
    git pull origin development
    docker ps
    docker rm -f a1a8f115e09c
    docker images
    docker rmi -f 194e14396ccc
    git status
    git branch
    docker build -t juno -f Dockrfile .
    docker images
    docker run --name juno -d -p 8080:5000 juno



