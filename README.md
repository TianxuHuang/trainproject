一站式模型训练与管理平台，支持多种模型版本和自定义数据集。
环境：
conda create -n train python==3.10
conda activate train
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple/
启动：
python manage.py runserver 8088





如果在Linux下运行，建议使用nohup命令后台运行服务器，要使用root用户。

nohup uv run manage.py runserver 8088 & 后台运行服务器，要使用root用户
vi nohup.out 查看服务器日志
tail nohup.out 查看最近日志
ss -tunlp | grep :8088 查看端口占用情况

nginx 配置在/etc/nginx/conf.d/huangtianxu.conf
重启 nginx 服务 ，要使用root用户
nginx -t && nginx -s reload
