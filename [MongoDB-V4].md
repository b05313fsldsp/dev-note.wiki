[MongoDB V4]
```
Firstly, should make the apt-sources-list clear, for example
Apt sources.list - Ubuntu 18.04 探索筆記

Then, install the mongodb-org 4.4 as follows.

Note : Ubuntu 20.04 安装最新版 MongoDB 数据库社区版教程

wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -

echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list

sudo apt-get update

sudo apt-get install -y mongodb-org

NOTE:

a@a-57:~/z-dev/tqs_ota$ sudo systemctl start mongod.service
a@a-57:~/z-dev/tqs_ota$ sudo systemctl status mongod.service
● mongod.service - MongoDB Database Server
Loaded: loaded (/lib/systemd/system/mongod.service; disabled; vendor preset:
Active: active (running) since Mon 2021-08-09 16:02:47 CST; 9s ago
Docs: The MongoDB 5.0 Manual
Main PID: 27636 (mongod)
CGroup: /system.slice/mongod.service
└─27636 /usr/bin/mongod --config /etc/mongod.conf

八 09 16:02:47 a-57 systemd[1]: Started MongoDB Database Server.

THEN

mongo --eval 'db.runCommand({ connectionStatus: 1 })'

OR

a@a-57:~/z-dev/tqs_ota$ mongod --version
db version v4.4.8
Build Info: {
"version": "4.4.8",
"gitVersion": "83b8bb8b6b325d8d8d3dfd2ad9f744bdad7d6ca0",
"openSSLVersion": "OpenSSL 1.0.2n 7 Dec 2017",
"modules": [],
"allocator": "tcmalloc",
"environment": {
"distmod": "ubuntu1604",
"distarch": "x86_64",
"target_arch": "x86_64"
}
}

AND

a@a-57:/etc/init.d$ sudo systemctl enable mongod.service
Created symlink /etc/systemd/system/multi-user.target.wants/mongod.service → /lib/systemd/system/mongod.service.

FYI