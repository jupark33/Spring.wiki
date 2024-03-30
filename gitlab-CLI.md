* gitlab docker install  
```console
docker run --detach --hostname localhost \
--publish 9443:443 --publish 9080:80 \
--publish 9022:22 --name gitlab \
--restart always \
--volume D:/various_home/gitlab_home/config:/etc/gitlab \
--volume D:/various_home/gitlab_home/logs:/var/log/gitlab \
--volume D:/various_home/gitlab_home/data:/var/opt/gitlab \
gitlab/gitlab-ce:latest
```
```console
 docker run --detach --hostname localhost \
--publish 9443:443 --publish 9080:80 \
--publish 9022:22 --name gitlab \
--restart always \
--volume D:/various_home/gitlab_home/config:/etc/gitlab \
--volume D:/various_home/gitlab_home/logs:/var/log/gitlab \
--volume D:/various_home/gitlab_home/data:/var/opt/gitlab \
gitlab/gitlab-ce:16.2.9-ce.0
```

* gitlab container shell , admin pw 변경 
```console
docker exec -it 3ec5012a0d16 /bin/sh
gitlab-rails console -e production
```

* gitlab KAS 활성화
```console
/etc/gitlab/agents/kas/config.yaml
apt-get update
apt-get install vim 

vim /etc/gitlab/gitlab.rb 
gitlab_kas['enable'] = true

apt-get install sudo 
sudo gitlab-ctl reconfigure
sudo gitlab-ctl restart 
sudo gitlab-ctl status 
```
