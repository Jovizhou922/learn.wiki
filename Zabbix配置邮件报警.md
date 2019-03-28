yum install mailx -y

vi /etc/mail.rc //某些邮箱客户端登录需要授权码如163，需要在WEB页面设置授权码

配置文件末尾添加以下内容

set from=test@163.com

set smtp=smtp.163.com

set smtp-auth-user=test@163.com

set smtp-auth-password= **不需要授权码的邮箱写邮箱密码&需要授权码的配置授权码**

set smtp-auth=login

********************************************************************************************************************

测试邮件发送是否正常

echo "test" | mail -s "testmail" test@163.com

********************************************************************************************************************

cd /usr/lib/zabbix/alertscripts

vi mailx.sh //编写发邮件脚本

#!/bin/bash

#send mail

messages=`echo $3 | tr '\r\n' '\n'`

subject=`echo $2 | tr '\r\n' '\n'`

echo "${messages}" | mail -s "${subject}" $1 >>/tmp/mailx.log 2>&1

修改权限

touch /tmp/mailx.log 

chown -R zabbix.zabbix  /tmp/mailx.log 

chmod +x /usr/lib/zabbix/alertscripts/mailx.sh

chown -R zabbix.zabbix /usr/lib/zabbix/

 ./mailx.sh test@163.com "test" "test"   //测试发邮件脚本是否可以正常工作 //此条尽量手动输入，复制进去有可能会发送不成功





