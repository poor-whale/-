## git的相关知识

### git操作中的各种状态

**Untracked:**未跟踪，此文件在文件夹中，但并没有加入到git库中，不参与版本控制，可以通过`git add.`状态变为Staged.

**Unmodify**文件已经入库，未修改

**Modified**文件已经修改，仅仅是修改，并没有进行其他操作，这个文件有两种去处，通过 git add可进入暂存 staged 状态，使用 git checkout则丢弃修改过,返回到unmodify状态,这个git checkout即从库中取出文件,覆盖当前修改

**staged:** 暂存状态.执行 git commit 则将修改同步到库中,这时库中的文件和本地文件变为一致,文件为Unmodify状态执行 git  reset HEAD filename
取消暂存,文件状态为Modified

### git的基本原理

**对着AI看了一个多小时，现在也是看明白了**

假设A创建了一个git的本地仓库

然后在GitHub创建了一个空仓库。

将它与本地文件关联，并为它起了一个名字origin。git remote add origin <远程地址>

然后A把本地仓库上传到了云端，此时云端和本地已经一样了。

------------------------------------------------------------------------------------------------------------------------------

B想和A协同工作。

那么B直接把A的远程仓库克隆到本地，这时候就可以协同工作了。

-----------------

**两个人如何协同工作**

比方说A，B都创建了各自的新分支 fenzhiA 以及fenzhiB

那么他们两的分支就与那一刻的main分支内容相同

这时候它们都会在各自的分支上开发

现在如果B改动了B1 B2文件，其中B1改完了，B2没有改完，那么他会把B1文件先添加到暂存区，就算B将B1文件上传至git仓库里，B2文件也安静的躺在B的电脑里面等待他修改。

现在B完成了分支的开发，于是推送他的分支去了云端并且提交了pr（合并请求），这时候A看到了就会审查完后，将两个分支合并。

但是如果B提交的时候，main分支已经发生了变化，这时候可以把远程的main分支与自己的fenzhiB合并，然后再推送到云端。

### 相关命令

A创建本地仓库

A创建云端仓库

A将云端仓库与本地仓库连接，并起一个主分支的名字main

A把本地仓库的内容上传到云端仓库

B克隆云端仓库到本地仓库

B在本地获取云端仓库的最新内容

B在本地创建新的分支：fenzhiB

B在本地切换到fenzhiB

B将a.md添加到暂存区

B将a.md上传到云端，并请求合并

A将fenzhiB与main合并

你的顺序**基本正确**，但有一些关键步骤需要补充和调整。以下是详细的步骤和对应的 Git 命令：

------

### 步骤分解与 Git 命令

#### **A 的初始操作**

1. 

	**A 创建本地仓库**

	```
	cd /path/to/project
	git init
	```

	- 

		在项目目录初始化 Git 仓库。

2. 

	**A 创建云端仓库（以 GitHub 为例）**

	- 

		在 GitHub 上点击 "New repository"，**不要**初始化 README、.gitignore 或 License（避免后续推送冲突）。

3. 

	**A 将云端仓库与本地仓库连接，并设置主分支为 main**

	```
	git remote add origin <远程仓库URL>
	git branch -M main  # 如果本地默认分支是 master，重命名为 main
	```

	- 

		`origin`是远程仓库的默认别名。

4. 

	**A 把本地仓库的内容上传到云端仓库**

	```
	git add .
	git commit -m "Initial commit"
	git push -u origin main
	```

	- 

		`-u`参数设置上游分支，后续可直接用 `git push`。

------

#### **B 的克隆与开发**

1. 

	**B 克隆云端仓库到本地仓库**

	```
	git clone <远程仓库URL>
	cd <项目目录>
	```

	- 

		克隆操作会自动：

		- 

			创建本地 `main`分支

		- 

			设置远程别名 `origin`

		- 

			将远程 `main`分支内容拉取到本地

2. 

	**B 在本地获取云端仓库的最新内容**

	```
	git checkout main         # 确保在 main 分支
	git pull origin main      # 拉取最新更改（此时通常已最新，但习惯性执行）
	```

	- 

		这一步确保 B 基于最新的 `main`分支创建新分支。

3. 

	**B 在本地创建新的分支：fenzhiB**

	```
	git checkout -b fenzhiB
	```

	- 

		创建并切换到 `fenzhiB`分支。

4. 

	**B 在本地切换到 fenzhiB**

	- 

		上一步已切换，如果已存在该分支则用：

		```
		git checkout fenzhiB
		```

5. 

	**B 将 a.md 添加到暂存区**

	```
	git add a.md
	```

	- 

		这**只**将 `a.md`的改动加入暂存区，准备提交。

	**⚠️ 遗漏的关键步骤：提交到本地仓库**

	```
	git commit -m "Add a.md"
	```

	- 

		必须执行 `git commit`将暂存区的内容保存到本地仓库的 `fenzhiB`分支中。

------

#### **B 发起合并请求**

1. 

	**B 将分支推送到云端，并请求合并**

	```
	git push -u origin fenzhiB
	```

	- 

		将本地 `fenzhiB`分支推送到远程，并在远程创建同名分支。

	- 

		然后，B 需要**在 GitHub 上创建 Pull Request（PR）**：

		1. 

			进入仓库页面，点击 "Pull requests" -> "New pull request"。

		2. 

			选择 `base: main`和 `compare: fenzhiB`。

		3. 

			填写标题和描述，点击 "Create pull request"。

------

#### **A 处理合并请求**

1. 

	**A 将 fenzhiB 与 main 合并**

	- 

		A 在 GitHub 的 PR 页面上：

		1. 

			审查代码更改。

		2. 

			确认无误后，点击 "Merge pull request" 按钮。

		3. 

			选择合并方式（如 "Create a merge commit"）。

		4. 

			合并完成后，可删除远程的 `fenzhiB`分支。

	**或者 A 在本地合并（不推荐，跳过代码审查）**

	```
	git checkout main
	git pull origin main        # 确保本地 main 最新
	git merge origin/fenzhiB    # 合并远程 fenzhiB 到本地 main
	git push origin main        # 推送合并后的 main
	```

------

### 🔁 **重要补充：处理 main 分支的更新**

在你的描述中缺少了一个关键环节：**B 在推送分支前，如果 main 分支已有更新，B 需要先将这些更新合并到自己的分支**。

**正确的完整流程**（在第 10 步之前）：

```
# 1. 确保在 fenzhiB 分支
git checkout fenzhiB

# 2. 获取远程最新信息（包括 main 分支的更新）
git fetch origin

# 3. 将远程 main 分支合并到当前分支
git merge origin/main
# 或使用变基（更推荐，历史更清晰）
git rebase origin/main

# 4. 如果有冲突，解决冲突后提交
git add .
git commit -m "Resolve merge conflicts"
# 如果是 rebase，则用 git rebase --continue

# 5. 推送分支（如果已推送过，可能需要强制推送）
git push origin fenzhiB
# 或 git push origin fenzhiB --force-with-lease
```

### 📋 修正后的顺序总结

1. 

	A: 本地初始化 → 创建远程仓库 → 关联并推送

2. 

	B: 克隆 → 切换到 main 并拉取最新 → 创建并切换至 fenzhiB

3. 

	B: 开发（修改文件）→ `git add`→ `git commit`（**关键步骤**）

4. 

	B: 推送前先合并最新的 main 到 fenzhiB（解决冲突）

5. 

	B: 推送 fenzhiB 到远程 → 在 GitHub 创建 PR

6. 

	A: 在 GitHub 审查 PR → 点击合并

### 💡 关键点提醒

- 

	**提交（commit）是必须的**：`git add`只是暂存，`git commit`才将更改保存到本地仓库历史。

- 

	**先同步，后推送**：在推送分支前，先合并最新的 `main`分支到自己的分支，避免冲突。

- 

	**使用 PR/MR 流程**：通过 GitHub/GitLab 的界面进行代码审查和合并，这是团队协作的标准做法。

你的理解方向完全正确，只需补充 `git commit`和“先同步 main”这两个关键操作即可。