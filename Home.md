### 0、前言
在以前读书的时候，实验室里面要求每天都要关电脑，有时候出去玩得晚了，懒得回实验室关电脑，又没有同学帮忙。于是就想，能不能通过什么手段实现远程关闭电脑。在网上搜索一番后，决定用 python + email，实现远程关闭电脑。
### 1、准备
* **python**： 3.5.2 **email**：163邮箱 **system**：Win10
* 安装依赖包email:在python安装目录下/Scripts下执行 : `pip install email`
* 设置163邮箱的POP3/SMTP服务 : 登录163邮箱 --> 设置 --> POP3/SMTP/IMAP --> 勾选POP3/SMTP服务
   
### 2、说明
执行py程序后，程序将每隔10分钟（时间可以自己设置）读取一次邮箱最新邮件，解析获得邮件主题，当主题为“关机”时，程序将关闭电脑，为“重启”时，将重启电脑。在长时间离开电脑时，可以将py程序跑起来，如果需要关机或重启，可以向邮箱发一封邮件即可
### 3、代码
```python
# -*- coding:utf-8 -*-
import os
import time
import poplib
import email
from email.header import decode_header
#========================================
# 读取Email，获取Email主题
#========================================
def getEmailSubject():
    read = poplib.POP3('pop.163.com')
    read.user('xxx@163.com')# 163邮箱用户名
    read.pass_('xxx')       # 163邮箱设置中的客户端授权密码
    allEmails = read.stat() # 读取邮件信息
    topEmail = read.top(allEmails[0], 0) # 获取最新的一封邮件
    tmp = []
    # 解码邮件，存入tmp
    for s in topEmail[1]:
        try:
            tmp.append(s.decode())
        except:
            try:
                tmp.append(s.decode('gbk'))
            except:
                tmp.append(s.decode('big5'))
    message = email.message_from_string('\n'.join(tmp))
    # 获取邮件主题
    subject = decode_header(message['Subject'])
    if subject[0][1]:
        subjectDecode = subject[0][0].decode(subject[0][1])
    else:
        subjectDecode = subject[0][0]
    return subjectDecode
#=========================================
# 检查Email的主题
#=========================================
def checkEmailSubject():    
    while True:
        subject = getEmailSubject()   
        print('check subject ...')
        print('subject is ' + subject)
        if subject == '重启':
            os.system('shutdown -r -t 3')
            break        
        if subject == '关机':
            os.system('shutdown -s -t 3')
            break
        time.sleep(600)  # 每10分钟检查一次
       
if __name__ == '__main__':
    checkEmailSubject()
```
4、结束语
     不过自打我工作半年来，一共也就只关过3、4次电脑