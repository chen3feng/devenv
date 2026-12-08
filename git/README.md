# Git 全局 Hook 管理器

## 安装

执行 ./install 安装

## 功能

对当前用户的所有 git 仓库设置全局钩子
安装后，仓库级别的 git 钩子（.git/hooks）依然会被执行，因此可以和现存的 hook 机制无缝整合。

## 扩展性

本系统的每个钩子脚本会自动执行同名的 `.d` 后缀的目录下所有具有可执行属性的且不以下划线（`_`）开头文件，
比如 `pre-commit` 钩子会自动执行 `pre-commit.d` 目录下的所有符合条件的文件，因此只要把文件放在此目录下即可，
不需要改动别处，也不影响其他钩子。

## 按 remote 自动切换 commit 身份

`identity-install` 让"某个主机上的仓库用一种身份提交，其余用另一种"。规则绑定在 **remote URL** 上，
所以同一个仓库 clone 到哪都生效，且不依赖目录结构。典型用途：个人仓库用 gmail，公司仓库用工作邮箱，
避免 agent 或自己顺手用全局身份提交。

```bash
./git/identity-install github.com 'CHEN Feng' chen3feng@gmail.com
```

它会：

1. 写入 `~/.config/devenv/identity/github.com.inc`，内容为：

   ```gitconfig
   [user]
       name = CHEN Feng
       email = chen3feng@gmail.com
   ```

2. 在 `~/.gitconfig` 里加一段 `# ###devenv-identity github.com###` 标记包裹的
   `includeIf "hasconfig:remote.*.url:..."`，覆盖 https / ssh / git / scp 几种 URL 形式。

要点：

- **不改动**全局 `user.name` / `user.email`，只在其之上按 remote 覆盖。
- 仓库自己的 `.git/config` 里显式设置的 `user.email` 优先级最高，会盖掉这里。
- 可重复执行：同一 host 重跑内容不变；不同 host 会追加各自的块，互不影响。
- 依赖 `includeIf "hasconfig:remote.*.url:"`，需要 Git >= 2.36。
- **已知边界**：还没有 remote 的新仓库（刚 `git init`）不满足任何匹配，会落回全局身份，
  在 `git remote add origin ...` 之后才切换。
- 需要改用其他身份时用同一命令重新指定 host/name/email 即可。
