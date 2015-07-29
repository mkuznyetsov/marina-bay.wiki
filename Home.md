To upgrade MongoDB from 2.4.10 to Mongo 3.0.3 it is requiered to upgrade to Mongo 2.6 first, and upgrade authorization. Here are steps to do it using DevBox:

1. Shutdown MongoDB daemon: `mongod --dbpath /var/lib/mongo --shutdown`
2. Install MongoDB 2.6.10.
To use Yum, create file in `mongodb-org-2.6.repo` in `/etc/yum.repos.d` with the following content:

    ```
    [mongodb-org-2.6]
    name=MongoDB 2.6 Repository
    baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64/
    gpgcheck=0
    enabled=1
    ```

    Now it is possible to install it:

    ```
    sudo yum install -y mongodb-org-2.6.10 mongodb-org-server-2.6.10 mongodb-org-shell-2.6.10 mongodb-org-mongos-2.6.10 mongodb-org-tools-2.6.10
    ```
Full guide for installation MongoDB on CentOS http://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/

3. Start mongod `mongod --dbpath /var/lib/mongo`
4. Upgrade Authorization model. To do so, open Mongo Shell and connect to `admin` database using `SuperAdmin` user (This user must have `userAdminAnyDatabase` role). Then, execute following command:
    ```
    db.getSiblingDB("admin").runCommand({authSchemaUpgrade: 1 })
    ```
 
    Full guide for upgrade http://docs.mongodb.org/manual/release-notes/2.6-upgrade-authorization/
5. Shutdown mongod `mongod --dbpath /var/lib/mongo --shutdown`
6. Now install MongoDB 3.0.3 and launch mongod `mongod --dbpath /var/lib/mongo`