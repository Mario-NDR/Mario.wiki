## 服务端部署指南
- Docker 部署  
  使用 docker-compose 一键部署  
  `docker-compose up -d`
- 直接部署  
  - 自动部署  
  `bash build.sh`
  - 手动部署  
    - 数据库部署：  
    创建一个 mongodb的数据库，用户名密码默认为 root@example，端口开放在 27017
    - 后端部署：    
    ```bash
    pip3 install -r requirements.txt
    python3 run.py
    ```
    - 前端部署：   
    1. 安装 nginx，将`ThirPath/web/default`移动到`/etc/nginx/sites-enabled/`下  
    2. 将 `ThirPath/web/dist.tar.gz`解压到 nginx web目录下
    3. `service nginx restart`
- 验证安装  
Docker 部署访问 `http://ip:9955  `  
直接部署访问 `http://ip:80 ` 