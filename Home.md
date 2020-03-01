# v2board安装教程 
## 本文基于v2board文档进一步修改完善,适合萌新,如有抄袭之处敬请谅解.

服务器:内存最好1G及以上,低于1G 会导致php无法安装等问题.

# 部署
### 1. 配置aaPanel或宝塔
你用aapanel或者宝塔都行 aapanel可以叫做国际版宝塔.  

你需要在 [aapanel](http://www.aapanel.com/)或者[宝塔](https://www.bt.cn/bbs/thread-19376-1-1.html) 选择你的系统获得安装方式。这里以 debian 作为系统环境进行安装。  

    `wget -O install.sh http://www.aapanel.com/script/install-ubuntu_6.0_en.sh && bash install.sh  ` 

安装完成后我们登陆 aaPanel 进行环境的安装。

选择使用LNMP的环境安装方式勾选如下信息  

☑️ Nginx 1.17

☑️ MySQL 5.6

☑️ PHP 7.3

以上环境版本号均为最低要求，选择 编译模式(aapanel用户请自行翻译英文)! 这里原文是快速安装,但是快速安装会导致环境不稳定.  
 
编译模式安装很耗时间 大约40分钟左右,请耐心等待.   

### 2.安装Redis   

aaPanel(宝塔) 面板 > App Store(软件商店) > 找到PHP 7.3点击Setting(设置) > Install extentions(安装拓展) > redis 进行安装。

### 3.解除被禁止的函数
aaPanel(宝塔) 面板 > App Store(软件商店) > 找到PHP 7.3点击Setting(设置) > Disabled functions(禁用函数) 将 `putenv proc_open pcntl_alarm pcntl_signal`从列表中删除。   

### 4.进入aaPanel(宝塔) 点击files(文件) 在wwwroot目录下创建一个文件夹为webv2b(此文件用作网站目录,名字可随意)  

## 安装V2Board   

通过SSH登录到服务器后访问站点路径如：    `cd /www/wwwroot/webv2b`  

以下命令都需要在站点目录进行执行。  

执行命令从 Github 克隆到当前目录。  

截止2020年03月01日 最新版本为1.1.2 如需其它版本请看v2board仓库  

    `# 1.1.2 为当前 V2Board 版本号  `
    `git clone -b 1.1.2 https://github.com/v2board/v2board.git ./`

执行命令下载 composer.phar 到当前目录。

    `wget https://getcomposer.org/download/1.9.0/composer.phar`

执行命令进行包安装。

    `php composer.phar install`   

安装过程中报错或者无法继续安装的请分配 swap，请将报错复制黏贴到google。  

复制.env.example文件为.env。

    `cp .env.example .env`

## 添加站点

aaPanel(宝塔) 面板 > Website(网站) > Add site(添加网站)

    `Domain：填入你指向服务器的域名`    
    `Database：MySQL`    
    `PHP version：PHP-73`    
    `Submit 完成创建。`   


完成创建后访问站点目录删除目录下的所有文件，.user.ini 文件需要在 aaPanel(宝塔) 下单独点击 Del 删除。

添加完成后编辑添加的站点 > Site directory(设置) > Running directory(运行目录) 选择 /public 保存。

添加完成后编辑添加的站点 > URL rewrite (伪静态) 填入伪静态信息。

    `location /downloads {`    
    `}`     
    `location / {  `     
	`try_files $uri $uri/ /index.php$is_args$query_string;  `    
    `}`     
    `location ~ .*\.(js|css)?$`     
    `{`     
        `expires      1h;`    
        `error_log off;`    
        `access_log /dev/null; `     
    `}`     


到此站点添加完成。

打开 .env 文件，修改数据库信息并保存。

    `DB_HOST=数据库地址`      
    `DB_PORT=3306`      
    `DB_DATABASE=数据库名`        
    `DB_USERNAME=数据库用户名`      
    `DB_PASSWORD=数据库密码`          
    `保存后请重新给予目录权限`      

    `# webv2b 请更改为你自己的网站目录且路径必须存在`      
    `chown -R www ../webv2b`   

执行命令进行面板的安装。     

    `php artisan v2board:install`

输入管理员账号密码，至此一切就绪，可以访问你的面板了。

6.配置定时任务   

aaPanel(宝塔) 面板 > Cron(计划任务)。

    `# webv2b 请更改为你的网站目录且路径必须存在`   
    `aapanel:`    
    `Type of Task：Shell Script`      
    `Name of Task：v2board`      
    `Period：N Minutes 1 Minute  (执行周期: N分钟  1分钟)`      
    `Script content(脚本内容)：php /www/wwwroot/webv2b/artisan schedule:run`    


根据上述信息添加每1分钟执行一次的定时任务。

## 7.启动队列服务  
队列服务将会应用在邮件发送等场景，请务必保证队列服务在后台运行正常。  

你可以使用 nohup 让其在后台运行，但是 nohup 无法保证队列服务不会退出。 使用 nohup 方式你需要在站点目录下执行如下命令：  
    `nohup php artisan queue:work > queue.log 2>&1 &`  

如果你想让队列服务长期保持稳定的在后台运作，你需要使用第三方软件如 supervisor 的 buff 加持。  

如何使用 supervisor 在 google 你会得到想要的答案。

8. 500 | Server Error 解决办法  

i. 将 .env 的 APP_DEBUG 改成 true  

ii. 清除缓存的配置 php artisan config:clear  

iii. 根据错误信息，修复问题  

iv. 将 .env 的 APP_DEBUG 改成 false  

v. 缓存配置 php artisan config:cache  

9. Caddyfile  
    `domain.com {`  
      `root /www/wwwroot/domain.com/public`   
      `fastcgi / 127.0.0.1:9000 php`  
      `rewrite {`  
        `to {path} {path}/ /index.php?{query}`  
      `}`  
    `}`  
