This is a step by step guide on how to enable CI of your thesis using travis:

## Step 1
Sign up for the [GitHub education pack](https://education.github.com/pack). This is not completely necessary, but very useful if you want a private repo. This will give you access to private repos on GitHub and private builds with travis.

## Step 2
Download the mqthesis source, and commit it as a new private repo.

## Step 3
Get your education pack from travis by signing in through [here](https://education.travis-ci.com/). Go to your profile page and turn on the thesis build.

## Step 4
Change the options in the .travis.yml file:

1. Delete or change the following block of code to your repo.
```  
  on:
    repo: stuartmead/mqthesis
```

2. Add your OAuth token to the following code block. You can use the travis command line client `travis setup releases`, or just add your api key directly into the api_key field (as it is a private build it won't be too bad)
```
  api_key:
    secure: ....
```
## Step 5
Don't panic, wait for the build to go through and check your releases page!