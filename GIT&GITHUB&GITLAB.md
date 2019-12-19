
#### 安装gitlab出现502的解决方案

修改gitlab.rb文件
root@chenrui:/etc/gitlab# vim /etc/gitlab/gitlab.rb
在gitlab.rb中添加
unicorn['worker_processes'] = 3
unicorn['worker_timeout'] = 60 