创建配置文件，内容如下
```
[Unit]  
Description=tutorial
After=syslog.target  
  
[Service]  
ExecStart=/usr/bin/java -jar -Xms256m -Xmx1G  -Dlog.level.console=warn -Dlog.level.ysb=info /web/webapps/tutorial-1.0.jar --spring.profiles.active=production 
SuccessExitStatus=143  
  
[Install]  
WantedBy=multi-user.target
```
配置文件放入/lib/systemd/system/tutorial.service

然后执行：

```Bash
systemctl enable tutorial.service
systemctl daemon-reload
```
之后可以使用
```Bash
service tutorial start
```
启动

以上内容中tutorial应该替换成自己的项目名