## Local Installation
If you choose to use a local Mongo database please follow the instructions from this [website](https://www.quackit.com/mongodb/tutorial/mongodb_installation.cfm) until you created your database. 
**It is important that you name your database Seed**
Download MongoDB from this [website](https://www.mongodb.com/try/download/community)
Install it.
Also Install MongoDB Compass
Open MongoDB Compass and connect to the database:
```
mongodb://localhost:27017/
```

Create a new Database called Seed
insert this link also to the .env file in the backend in the DATABASE_URI variable.

Then follow the installation tutorial by running this command:
```
npm run database
```

Then the database should be set up.

## Cloud Database
For a database in the cloud use this [website](https://cloud.mongodb.com).
Create an account and create your first project.
Create your Cluster and create your database.
**It is important that you name your database Seed**
Click on _Network Access_ in the left side bar and add your ip address of your server or let all ips connect.
Go back to your clusters.
Click on _connect _to create your database user.
And click on _Connect your Application_ use the node.js driver on Version 3.0
and copy the uri into the mongodatabase.js file.