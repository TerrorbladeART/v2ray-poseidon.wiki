**本文基于官方修改,进一步进行说明.如有不足,敬请指点**    
- v2board是一个全新的面板   
- v2ray-poseidon是一个v2ray的预设，可以与v2board进行对接   
- ws + tls为v2ray的传输模式为websocket + tls   

### v2board
1. [安装配置v2board](https://github.com/TerrorbladeART/v2ray-poseidon/wiki) 
2. 添加摘要  
<img src="https://github.com/ColetteContreras/v2ray-poseidon/wiki/images/v2board-add-server.png">    
3. 设置并查看你的密钥   
<img src="https://github.com/ColetteContreras/v2ray-poseidon/wiki/images/v2board-get-your-token.png">   

### v2ray-poseidon
1. 安装v2ray-poseidon
    curl -L -s https://raw.githubusercontent.com/ColetteContreras/v2ray-poseidon/master/install-release.sh | sudo bash     

2. 配置v2ray-poseidon    

修改/etc/v2ray/config.json，改成以下内容          
```
{
      "poseidon": {
        "panel": "v2board",         // 这一行必须存在，且不能更改
        "nodeId": 1,                // 你的节点 ID 和 v2board 里的一致
        "license_key": "PUT YOU LICENSE KEY HERE",      // 你获得的 v2ray-poseidon 的授权码写到这里，期待后面直接在 v2board 里配置该项内容
        "checkRate": 60,            // 每隔多长时间同步一次配置文件、用户、上报服务器信息
        "webapi": "http or https:   //YOUR V2BOARD DOMAIN",// v2board 的域名信息
        "token": "v2board token",   // v2board 和 v2ray-poseidon 的通信密钥      
         // **限速配置根据需求自行删除设置start**
        "speedLimit": 0, // 节点限速 单位 字节/s 0 表示不限速
        "user": {
       "maxOnlineIPCount": 0,  // 用户同时在线 IP 数限制 0 表示不限制
      "speedLimit": 0         // 用户限速 单位 字节/s 0 表示不限速
    },
         // **限速配置根据需求自行删除设置end**
        "localPort": 10084 // 本地 api, dokodemo-door,　监听在哪个端口，不能和服务端口相同
      }
    }
```
3. 生成tls证书    
[按这个教程生成证书](https://toutyrater.github.io/advanced/tls.html)生成完成证书后，把证书放到目录中，v2board生成的配置会去/ home目录下找证书
这个教程目前大多数人反应无法生成, 请去freessl.cn申请一年期限的域名. 得到xxx.pem 和 xxx.key两个文件 
        
将xxx.pem 格式改为v2ray.crt 并和key上传至/home目录下       

所以必须放到这里。可以运行以下两条命令
```
$ cp /etc/v2ray/v2ray.crt /home/
     /etc/v2ray/v2ray.key /home/
```

4. 启动v2ray
```
$ service v2ray restart
```

5. 查看日志
```
$ /usr/bin/v2ray/v2ray -config /etc/v2ray/config.json    
$ tail -f /access.log /error.log
```   
6. 海底光缆中转

<img src="https://github.com/TerrorbladeART/v2ray-poseidon/blob/master/WechatIMG22.png">

大多数都是使用端口转发, 比较贴合实际,也比较快速方便         
端口转发有很多,iptables brook甚至firewall 等等等这里不一一讲解, 需要的请google.    
这里拿常见的iptables做讲解. 
    
下载安装iptables       
```
本地监听端口 : 10417(随意)   
要转发的IP: A.B.C.E.F.myv2ray.me.in.io   
要转发的端口: 443      
请结合图片进行自行设置, 都是大同小异,没啥区别.   
```
感谢 V2P V2B V2R 还有V2啥      
谢谢!~~  


