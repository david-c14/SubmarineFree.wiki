# Cross compiling a vcvrack plugin using github actions

## abstract

Previously I had the luxury of being able to do non-work stuff on my work PC. This meant that I could compile my plugins for Microsoft Windows at work, while compiling them for linux at home. That's not been an option for a while, so my only development environment is Ubuntu 16.04 at home.  

Getting an plugin into the vcv library means that it will be automatically built and zipped for all three of the supported platforms, but it usually takes a few days for the changes to be reviewed and built, sometimes users are asking for platform specific builds sooner.   Or you might want to put a beta out there for people to look at, without committing that to the library.  There are usually people on the forums who are willing to compile a plugin for you, but now that GitHub provides GitHub actions for CI/CD; I thought I would try to use their virtual machines to get platform specific builds done on my own terms.

In this article I discuss what I have working in my projects, how they do their job, and what options you have if you want to do something similar, but perhaps not identical.

## background

GitHub actions are CI/CD tools. They provide virtual machines and script runners that can perform build, test and other operations on the contents of your repositories. Typically they start automatically in response to certain triggers, and they run non-interactively until they either complete successfully, or get stopped by something like a compilation error.

[GitHub Actions Documentation](https://help.github.com/en/actions)

## getting started

Typically GitHub workflows live in your own repository in the `/.github/workflows` directory, and they make use of actions which might be in your repository under `/.github/actions` they might be published by third parties and be available in the GitHub marketplace.

I built a workflow that is triggered when I publish a release. It builds a distribution for each of the three supported platforms, and adds that distribution zip as a binary file to the newly published release. It then takes those three zipfiles and repackages them as a single multi-platform zip file.

There are lots of different triggers available, workflows can be run after every check-in, or after completion of pull requests. But they can also be run when people create, update, or close issues; or all kinds of other events.

You might prefer to create a release and builds automatically after every check-in, or merge, or PR. This article doesn't cover those specifics, but it might give you an idea of where to start.

## workflow

The workflow is written in [YAML](https://yaml.org/) and lives in a file in the `/.github/workflows` directory of your repository. You can give it any sensible name, what it does and when it does it, is defined within the workflow file itself; when an event occurs in a repository, GitHub will check the workflows and see if they should be run. 

Note that because workflows are in a repository, they are versioned.

Here is my `buildRelease.yml` file. A workflow which does all the work to build the distributions and attach them to the release:

```yaml
on:
  release:
    types: [published]
name: Release
env:
  RACK_SDK_VERSION: 1.1.6
jobs:
  buildLinux:
    name: Build Linux
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@master
    - name: Build Linux
      uses: ./.github/actions/build_linux
    - name: upload zip
      run: sh ./.github/actions/upload_zip/script.sh ${{ secrets.GITHUB_TOKEN }}
  buildWindows:
    name: Build Windows
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@master
    - name: Build Windows
      uses: ./.github/actions/build_win
    - name: upload zip
      run: sh ./.github/actions/upload_zip/script.sh ${{ secrets.GITHUB_TOKEN }}
  buildOsx:
    name: Build OSX
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@master
    - name: Build OSX
      uses: ./.github/actions/build_osx
    - name: upload zip
      run: sh ./.github/actions/upload_zip/script.sh ${{ secrets.GITHUB_TOKEN }}
  combineDist:
    name: Combine Distributions
    runs-on: ubuntu-latest
    needs: [buildLinux, buildWindows, buildOsx]
    steps:
    - uses: actions/checkout@master
    - name: combine zip
      run: sh ./.github/actions/combine_zip/script.sh ${{ secrets.GITHUB_TOKEN }}
```

Let's break it down:

### head

```yaml
on:
  release:
    types: [published]
name: Release
env:
  RACK_SDK_VERSION: 1.1.6
```

At the top we have the triggers for this workflow. The workflow will run when a ```release``` event occurs, and we have specifically filtered that to a subset of just ```published```. So this will run when I publish a release; either by changing the state of a release to publish, or I create it in the published state.

We give the workflow a name ```Release``` which is the internal name that the GitHub actions system will know it by. The actual file name of the yaml file is irrelevant to the workflow engine, this internal name is important.

Finally in this section I have defined an environment variable which I will use in several steps. Environment variables can be also be defined per job or per step if they have a more limited scope.

### jobs

```yaml
jobs:
  buildLinux:
    name: Build Linux
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@master
    - name: Build Linux
      uses: ./.github/actions/build_linux
    - name: upload zip
      run: sh ./.github/actions/upload_zip/script.sh ${{ secrets.GITHUB_TOKEN }}
```
