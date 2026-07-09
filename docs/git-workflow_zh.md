# 仓库后续更新提交流程

这个仓库已经配置为独立 Git 仓库，后续你更新代码时可以直接按下面流程操作。

## 日常更新

```bash
git status
git add .
git commit -m "说明这次改了什么"
git push
```

## 推荐提交说明写法

- `fix: 修复 ESP32-S3 启动问题`
- `feat: 新增 显示屏 适配`
- `docs: 更新烧录说明`
- `refactor: 整理音频初始化逻辑`

## 提交前建议检查

1. 确认 `build/`、`managed_components/`、`sdkconfig` 等临时或本地文件没有被提交。
2. 确认修改内容确实在当前仓库目录 `D:\esp\project\xiaozhi-esp32-main` 内。
3. 如果改了说明文档，优先同步更新 `README_zh.md`。

## 首次遇到冲突时

如果 Git 提示远程有新内容，先执行：

```bash
git pull --rebase
```

如果有冲突，解决文件冲突后继续：

```bash
git add .
git rebase --continue
git push
```

## 常用查看命令

```bash
git status
git log --oneline -5
git diff
```

## 当前远程仓库

```bash
https://github.com/zhongkenny/ESP32S3-Robot-MAIN.git
```
