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


********************************************************************************************************************

Zabbix web配置

# **管理-报警媒介类型-创建媒体类型**

名称：Zabbix-alert //自定义

类型：脚本

脚本名称：mailx.sh //之前创建的脚本名称

脚本参数：{ALERT.SENDTO}  {ALERT.SUBJECT}  {ALERT.MESSAGE}  //添加此三项参数，分别为发送地址、主题、信息

# **管理-用户-Admin-报警媒介**

类型：Zabbix-alert //选择上面刚创建的媒体类型

收件人：test1@163.com //接收报警邮件地址

其他内容保持默认或根据需求进行配置

**配置完成后点击“更新”**

**配置-动作-创建动作**

**动作**

名称：Mailx

新的触发条件：主机群组、= 、test“此处更换为已创建的需要监控的对象群组”

**操作**

默认操作步骤持续时间：60 

默认标题：{TRIGGER.STATUS}:{TRIGGER.NAME}

消息内容：  
  告警主机:{HOST.NAME}  告警 IP:{HOST.IP}  告警时间:{EVENT.DATE}-{EVENT.TIME}  告警等级:{TRIGGER.SEVERITY}  告警信息:{TRIGGER.NAME}:{ITEM.VALUE}  事件ID:{EVENT.ID} //收到的报警邮件的详细类型

操作步骤细节 

操作类型：发送消息

发送到用户：Admin (Zabbix Administrator)

仅送到：Zabbix-alert //此处需要选择

**恢复操作**

默认标题：{TRIGGER.STATUS}:{TRIGGER.NAME}

消息内容：
  告警主机:{HOST.NAME}  告警 IP:{HOST.IP}  告警时间:{EVENT.DATE}-{EVENT.TIME}  告警等级:{TRIGGER.SEVERITY}  告警信息:{TRIGGER.NAME}:{ITEM.VALUE}  事件ID:{EVENT.ID} //收到的报警邮件的详细类型

操作步骤细节 

操作类型：发送消息

发送到用户：Admin (Zabbix Administrator)

仅送到：Zabbix-alert //此处需要选择

systemctl restart zabbix-server //重启服务









