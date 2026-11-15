### **1.更新 Git** 

确保 WSL2 中的 Git 是最新版本：
```bash
sudo apt-get update && sudo apt-get install git -y
```

### 2.配置用户信息

设置Git用户名和邮箱：
```bash
git config --global user.name "YourGitHubUsername"
git config --global user.email "your-email@example.com"
```

### 3.生成SSH密钥，用于免密登录GitHub
```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"  # 一路回车默认配置
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub  # 复制输出的公钥，到 GitHub Settings → SSH and GPG keys 添加
```
