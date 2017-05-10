## Python 项目使用基本规范

### virtualenv 的使用

Python 项目通用的 [Makefile](https://gist.githubusercontent.com/icaiying/ee8dbd2e5ce240c1c1d20532d33c4448/raw/db1149c72a279bde3ddfb2caca85d80be5acb20f/Makefile)

```bash
# 创建 python2 的项目
virtualenv -p python venv
# 创建 python3 的项目
virtualenv -p python3 venv
# 激活 python 环境
source venv/bin/activate
```