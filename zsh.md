
``` Oh-My-Zsh
git reset --hard && git switch $(git_develop_branch) && git pull && npm install -f && git checkout x
grhh && gswd && gl && npmF && gcb x
```

#### new a branch base on develop branch
``` Oh-My-Zsh
git checkout x from_branch && npm install -f
gcb x f && npmF
```

#### hard reset branch/push/rebase
``` Oh-My-Zsh
git reset --hard origin\$(current_branch)
groh

git push origin $(current_branch)
ggp

git rebase $(git_develop_branch)
grbd
```

#### library build command 
``` Oh-My-Zsh
npm run packagr && cd dist && npm pack && cd ..
npm publish ./dist
```

### Angular
#### skip share analytics
``` Oh-My-Zsh
NG_CLI_ANALYTICS=ci && npmst
```

#### lagacy run
``` Oh-My-Zsh
NODE_OPTIONS=--openssl-legacy-provider npmst
```