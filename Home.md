## 如何为中文版贡献翻译/审校

## Prerequisites

   * Github Account
   * Forked version of kubernetes-docs-cn

## Prepare translation
   1. Fork the repository to your own repository
      * login and goto https://github.com/kubernetes-docs-cn/kubernetes-docs-cn.git
      * click Fork and choose your own personal account
   2. Clone the repository
      * git clone git@github.com:${USER_NAME}/kubernetes-docs-cn/kubernetes-docs-cn.git
   3. Add upstream to your repository
      * git remote add upstream git@github.com:kubernetes-docs-cn/kubernetes-docs-cn.git
      * Add the “PullRequest” Git alias (macro) to your Git config edit .git/config and add the following lines:
       
   ```
       [alias]
           pr = "!f() { git fetch upstream pull/$1/head:pr/$1; }; f"
   ```

   
   4. Catch up with latest updates:
      * 确定好你目前正在翻译的内容, excel里面有每个人负责翻译的部分
      * git checkout guides    **#guides替换为你要翻译的部分**
      * git pull --rebase upstream guides  **#guides 替换为你要翻译的部分**
      * git checkout -b chapter/title
   
   5. Translate
   6. Send pull request
   7. Wait for review
   8. Review and modify
   9. Wait for merge
   10. Merge to guides branch 