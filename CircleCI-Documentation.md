## Current

### Deploy Lambda Source
- `publish` script zips up node/python source code and deploys to appropriate S3 path
#### Feature Branch
- `sandbox/{branch_name}/`
#### Master
- `dev/{commit_sha}/`
#### Tag
- `{version}/`

### Deploy API
- Depending on the build target, cloudformation will deploy or update a different stack
#### Feature Branch
- Deploys or updates a stack named `CodesplainFeature-{branch_name}` based on the current template described in `featureBranchDeploy.yaml`
#### Master Branch
- Runs `update-stack` on the `CodesplainDev` stack (api.codesplain.io/dev)   
- Runs `update-stack` on the `Codesplain-Local` stack (api.codesplain.io/sandbox)   
- (Currently will not update the templates, working on this now)
#### Tag
- (Currently doesn't deploy any stack, only publishes lambda zips, working on this now)

### Clean Up Stacks
#### Master Branch
- Calls `scripts/clean` and `scripts/featureBranchName.py` which removes the stack tied to the feature branch that was merged

## TODO

- Deploy Tag builds to a new API environment
- Use python testing
- Remove `nom test`