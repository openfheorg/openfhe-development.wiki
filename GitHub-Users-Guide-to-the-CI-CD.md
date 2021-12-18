OpenFHE GitHub Actions Pipeline
===============================

Introduction
------------

This documentation is about the CI/CD Transition from GitLab pipeline to GitHub Actions workflow. It is also intended to improve our CI/CD capabilities in the new GitHub environment.
Directory structure

Repository: https://github.com/openfheorg/openfhe-temp

```
├── .github
│   ├── actions                       <-- Custom GitHub actions
│   │   └─ default_builder            <-- Custom GitHub actions to bootstrap the build
│   │       └── action.yml            <-- Custom action file, defines the steps for a given configuration, cmake -> build -> unittest -> benchmark -> extras
│   ├── workflows                     <-- GitHub workflows(pipelines)
│       ├── custom.yml                <-- Runs on-demand a single build of a custom configuration (this can turn all the knobs)
│       ├── main.yml                  <-- Runs when a branch is merged to main, uses reusable_workflow
│       ├── manual.yml                <-- Runs on-demand with parameters
│       ├── pull-request.yml          <-- Runs when a pull-request is created, uses reusable_workflow
│       └── reusable_workflow.yml     <-- A workflow that handles the default builds and tests the important configurations, uses default_builder/action.yml
```

OpenFHE Workflows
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

![pull_request_workflow_diagram](./images/Github-Users-Guide-to-OpenFHE-CI-CD/pull_request_workflow_diagram.png)

The test configurations for each job are shown in the table below

Build name | Build UnitTest | Build Benchmark | Build Extras | With TCM | With debug | Backend
-- | -- | -- | -- | -- | -- | --
default | ON | OFF | OFF | OFF | OFF | Not Set
mb2_debug | ON | OFF | ON | OFF | ON | 2
mb2_tcm | ON | OFF | ON | ON | OFF | 2
mb4_noflag | ON | OFF | ON | OFF | OFF | 4
mb4_debug | ON | OFF | ON | OFF | ON | 4
mb4_tcm | ON | OFF | ON | ON | OFF | 4
mb6_noflag | ON | OFF | ON | OFF | OFF | 6
mb6_debug_tcm | ON | OFF | ON | ON | ON | 6
mb6_tcm | ON | OFF | ON | ON | OFF | 6
mb2_natopt | ON | ON | ON | ON | OFF | 6

Main Workflow
-------------

The main workflow runs whenever a pull-request is merged to the main branch. The build is similar to the pull-request build, but It also runs the Pages job which builds and publishes the doxygen apidocs in GitHub pages.

![main_workflow_diagram](./images/Github-Users-Guide-to-OpenFHE-CI-CD/main_workflow_diagram.png)

Manual Workflow
---------------

The manual pipeline is a workflow that can be run with custom parameters. It also allows running specific selected jobs.

![manual_workflow_diagram](images/Github-Users-Guide-to-OpenFHE-CI-CD/manual_workflow_diagram.png)

### Run manual workflow

1. Go to the openfhe-temp repository at this URL:  https://github.com/openfheorg/openfhe-temp

2. Click on the Actions tab on the center of the upper menu ..

![run_manual_workflow_step2](images/Github-Users-Guide-to-OpenFHE-CI-CD/run_manual_workflow_step2.png)

3. You will see three Github Workflows on the left side

![run_manual_workflow_step3](images/Github-Users-Guide-to-OpenFHE-CI-CD/run_manual_workflow_step3.png)

4. Click on the Run Manually  workflow

5. When the Run Manually workflow is selected, you will see a Run Workflow button on the right side of the screen. When you click on the Run Workflow button, a dialog window with inputs will be opened.

![run_manual_workflow_step5](images/Github-Users-Guide-to-OpenFHE-CI-CD/run_manual_workflow_step5.png)

6. Select or check the relevant options and click Run workflow green button on the lower section of the dialog

