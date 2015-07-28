Steps for upgrading MongoDB 2.4.10 to 3.0.3 on DevBox

1. Shutdown mongod: `mongod --dbpath /var/lib/mongo --shutdown`
2. Install binaries of MongoDB 2.6.10. Guide for installation MongoDB for CentOS http://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/
3. Start mongod
4. Upgrade Authorization model. Guide for upgrade http://docs.mongodb.org/manual/release-notes/2.6-upgrade-authorization/
5. Shutdown mongod
6. Now install MongoDB 3.0.3 and launch `mongod --dbpath /var/lib/mongo`