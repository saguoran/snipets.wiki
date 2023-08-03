### Commands
``` Oh-My-Zsh
# git
# new a branch base on develop branch
git reset --hard && git switch $(git_develop_branch) && git pull && npm install -f && git checkout x
grhh && gswd && gl && npmF && gcb x

# new a branch base on develop branch
git checkout x from_branch && npm install -f
gcb x f && npmF

# hard reset branch by origin
git reset --hard origin\$(current_branch)
groh

git push origin $(current_branch)
ggp

git rebase $(git_develop_branch)
grbd

# library build command 
npm run packagr && cd dist && npm pack && cd ..
npm publish ./dist

# skip share analytics
NG_CLI_ANALYTICS=ci && npmst

# lagacy run
NODE_OPTIONS=--openssl-legacy-provider npmst
```