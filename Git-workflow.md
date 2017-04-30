http://nvie.com/posts/a-successful-git-branching-model/ (adopted for monorepo)

## Start new module
`git checkout -b hl7-model/develop`

## Start new feature in module
`git checkout -b initial-model-finished hl7-model/develop`

## Finish feature in module
    git checkout hl7-model/develop
    git merge --no-ff initial-model-finished
    git branch -d initial-model-finished
    git push origin hl7-model/develop
