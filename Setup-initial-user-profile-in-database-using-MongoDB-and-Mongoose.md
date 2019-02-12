Now that we have our landing page set up, we need to store the users and their information. We are going to use mongoose that interacts with MongoDB.
# Steps to set up user database:
1. Visit the provided link to download MongoDB: https://www.mongodb.com/download-center/community. Go to **Server**, and download the file to your computer. The zip file is a recommendation since it will be easier to unzip without any installation.
2. Unzip the file, inside the file, go to **_bin_** folder, there are 2 files that are needed to set up the database which are **_mongo_**(MongoClient) and **_mongod_**(MongoServer).
3. Create a folder name _MongoData_. Open your terminal, makes sure to **Run As Administrator** if you are using Windows, go to the directory of the unzip file, it should be something like this `C:\Users\James\Desktop\mongodb-win32-x86_64-2008plus-ssl-4.0.6\bin>`, type `mongod --dbpath "the path you have created folder MongoData"` and run it. If it succeed, you would see something like this appear on the terminal: `2019-02-10T22:13:50.065-0500 I NETWORK  [initandlisten] waiting for connections on port 27017`. This means that we have just started running the server and it is waiting for connection on port **27017**. 
4. Visit the provided link: https://robomongo.org/download, download and install RoboMongo. Remember to choose **"Download Robo3T"**.
5. Open a new terminal, go to your project directory and type `node server.js`.
6. Open RoboMongo/Robo3T, inside the small pop-up window, click **Create** and then **Save**. Finally, click **Connect**. On your left hand side, you should be able to see the toggle tree, choose **myapp** and go to **Collections**, then go to **users**. Here you can insert new document or remove document by simply right-click on **users** to populate the data. 

* When insert documents, please follow the structure has been provided on the file _user_model.js_ in the folder _database_models_.

* Youtube Link: https://www.youtube.com/watch?v=pWbMrx5rVBE