***
### [開発] Liferay 埋め込み部品からのhttpsへの遷移に失敗する

application.properties に、こんな↓↓一行を追記すれば良い
server.tomcat.protocol-header=x-forwarded-proto

tag.
x-forwarded-proto liferay http https tomcat Spring Springboot 

ref.
Fixing Mixed Content Warnings in Liferay DXP, October 27, 2016
http://www.xtivia.com/liferay-dxp-fixing-mixed-content-warnings/

***
### 

***
### 

***
### 


***
### 

***
