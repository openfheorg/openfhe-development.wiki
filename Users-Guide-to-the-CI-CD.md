OpenFHE GitHub Actions Pipeline
===============================

Introduction
------------

This documentation is about the CI/CD Transition from GitLab pipeline to GitHub Actions workflow. It is also intended to improve our CI/CD capabilities in the new GitHub environment.
Directory structure

Repository: https://github.com/openfheorg/openfhe-temp

```
├── .github
│   ├── actions                <-- Custom GitHub actions
│   │   ├── default-builder    <-- Custom GitHub actions to bootstrap the build
│   │   └── action.yml         <-- Custom action file
│   ├── workflows              <-- GitHub workflows(pipelines)
│       ├── main.yml           <-- Runs when a branch is merged to main
│       ├── manual.yml         <-- Runs on-demand with parameters
│       ├── pull-request.yml   <-- Runs when a pull-request is created
```

PALISADE Workflows
------------------

A workflow is a configurable automated process made up of one or more jobs. 
Workflow files use YAML syntax, and must have either a .yml or .yaml file extension.

Actions are individual tasks that we can combine to create jobs and customize our workflow. 
We created a custom action that wraps up all the common functionality on our jobs.

### Features

* Custom Github Actions (default-builder)
* Workflows are separated into three YAML files (main.yml manual.yml  pull-request.yml)
* Manual pipeline that can be run with a custom parameters
* Build and deploy docs to Github pages only on main branch
* Jobs run in parallel
* The benchmark outputs are exported as artifacts
* Runs on a self-hosted runners

Limitation ⚠
-------------

We need to Add multiple runner to support concurrent Job [One self-hosted runner can only run one job at a time]

Pull request Workflow
---------------------

This workflow will run whenever a pull request is created against the main branch. The pull request will run the default job as well as all the build jobs.

![pull_request_workflow_diagram](./images/pull_request_workflow_diagram.png)

Main Workflow
-------------

The main workflow runs whenever a pull-request is merged to the main branch. The build is similar to the pull-request build, but It also runs the Pages job which builds and publishes the doxygen apidocs in GitHub pages.

![main_workflow_diagram](./images/main_workflow_diagram.png)

Manual Workflow
---------------

The manual pipeline is a workflow that can be run with custom parameters. It also allows running specific selected jobs.

![](images/manual_workflow_diagram.png)

### Run manual workflow

1. Go to the openfhe-temp repository at this URL:  https://github.com/openfheorg/openfhe-temp

2. Click on the Actions tab on the center of the upper menu ..

![run_manual_workflow_step2](images/run_manual_workflow_step2.png)

3. You will see three Github Workflows on the left side

![run_manual_workflow_step3](images/run_manual_workflow_step3.png)

4. Click on the Run Manually  workflow

5. When the Run Manually workflow is selected, you will see a Run Workflow button on the right side of the screen. When you click on the Run Workflow button, a dialog window with inputs will be opened.

![](images/run_manual_workflow_step5.png)

6. Select or check the relevant options and click Run workflow green button on the lower section of the dialog

