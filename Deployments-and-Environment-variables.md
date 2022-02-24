### Environment Variables

Note that we store environment variables in two places. Commands to help us find out what changed are further below.

* AWS Parameter store - this contains every private (server) environment variable, e.g. group names, DRS secrets, etc. Referenced in `serverless.yml`.

* Circle CI - This contains every PUBLIC environment variable we want in the project. This needed when building the project and is referenced in `.circleci/config.yml`.

### Deploying to production - what to do first

Make sure `main` is updated with all features we want from the `develop` branch

Check what's going to be deployed. Terminal commands:

`git checkout main`

`git pull`

Visit [Circle CI main success builds](https://app.circleci.com/pipelines/github/LBHackney-IT/repairs-hub-frontend?branch=main&status=success)

Find the most recently deployed branch (ie all steps green) and copy the SHA. (see highlight, right of
image)

![circleci_recent](https://user-images.githubusercontent.com/1370570/132870415-670e53cf-3cca-4191-bd3e-4d76b5873ac7.jpg)

Look some key parts of the config and what will change when we deploy

Do some careful checks if the correct variables are set for production, and a quicker overall summary.

Terminal commands to help you know you what to check

`git diff <SHA>..HEAD serverless.yml`

May contain references to feature flags. These should be checked in [Circle CI config](https://app.circleci.com/settings/project/github/LBHackney-IT/repairs-hub-frontend/environment-variables?return-to=https%3A%2F%2Fapp.circleci.com%2Fpipelines%2Fgithub%2FLBHackney-IT%2Frepairs-hub-frontend%3Fbranch%3Dmain) for the expected values . 

Of course we may want to keep some features disabled on prod.

`git diff <SHA>..HEAD .circleci/config.yml`

May contain references to values stored in AWS parameter store. E.g. group names and other private variables only used by the Node backend. Check that production AWS parameter store has the right value for everything here.

`git diff <SHA>..HEAD --name-status`

General summary of changes. Do a quick look and make sure we're not doing anything odd.

Check merged PRs

`git log <SHA>..HEAD --oneline | grep Merge`

You can skip all PRs that were merged to develop

### Deploying and rolling back

Once happy with the above, visit [Circle CI main builds](https://app.circleci.com/pipelines/github/LBHackney-IT/repairs-hub-frontend?branch=main).

Find the most recent build and approve the deploy by clicking the thumbs up.

![circleci_approve](https://user-images.githubusercontent.com/1370570/132870629-1512bf2a-6337-4d44-9f0d-f54c63664906.jpg)

If the deploy succeeds but we get unexpected behaviour and we can't debug the issue, we have the option to redeploy the previous version. Just find the previous build and click rerun from start, then approve the deploy step 

![circleci_rerun](https://user-images.githubusercontent.com/1370570/132870666-cf3ae9ce-e93e-4712-b999-dcdc814cdc5b.jpg)
