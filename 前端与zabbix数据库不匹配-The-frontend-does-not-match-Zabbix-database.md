The frontend does not match Zabbix database

zcat /usr/share/doc/zabbix-server-mysql-4.0.0/create.sql.gz | mysql -uzabbix -p -h 172.16.8.243 zabbix

此条导入数据到数据库zabbix中的命令中zabbix-server-mysql版本与服务器安装版本不一致所导致

通过cd /usr/share/doc/查看服务器安装zabbix-server-mysql版本为zabbix-server-mysql-4.0.5

修改zcat /usr/share/doc/zabbix-server-mysql-4.0.0/create.sql.gz | mysql -uzabbix -p -h 172.16.8.243 zabbix 为 zcat /usr/share/doc/zabbix-server-mysql-4.0.5/create.sql.gz | mysql -uzabbix -p -h 172.16.8.243 zabbix

