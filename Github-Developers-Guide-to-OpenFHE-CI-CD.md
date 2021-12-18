GitHub Actions and Workflows
============================

The [GitHub Documentation](https://docs.github.com/en/actions) is the best resource for syntax, feature detail, and abilities of the CI/CD.


actions
-------

GitHub Actions are used to create function like abilities to the CI/CD. Thus reducing the scripting, lines of code, and complexity of the [workflows](#workflows).
There is currently a single action to help build and test a given configuration [.github/actions/default_builder/action.yml][1].
The flow of this actions is:

1. Cmake configuration based on *inputs*
2. Build the configuration
3. Run unittests on the configuration
4. If benchmarking is requested via *inputs* run the benchmarks (takes a long time)
5. If extras are requested via *inputs* run the extra binaries

The actions are flexible as when can pass `inputs` which can be seen in first section of the [.github/actions/default_builder/action.yml][1].
These inputs can be used throughout the action.yml to change behaviour.


### Current Action Inputs

We currently have the following inputs supported:

* module_name - friendly string identifier for the configuration
* cmake_args - fully customizeable string to override all previous arguments
* native_backend - sets the NATIVE_SIZE
* mathbackend - set the MATHBACKEND
* with_debug - enables the Debug build type
* with_tcm - enables TC malloc 
* run_extras - enables the build and executation of extras.
* with_nativeopts - enables native optimizations
* run_benchmark - runs benchmarking


### Adding New Inputs

To add new input to the `input` section in the [.github/actions/default_builder/action.yml][1]. 
Take care that the type, required, and default values do not alter the existing behavior of the important [workflows](#workflows)
After adding the parametner to [action.yml][1] you must set it using the `with` field, shown below, in any workflow that you want to use the new parameter.

```yml
uses: ./.github/actions/default_builder
with:
    module_name: mb4_tcm
    mathbackend: 4
    with_tcm: true
    run_extras: true
```


workflows
---------

When designing the workflows for OpenFHE we too the approach of bundling a configuration together. 
This influenced how the [action.yml][1] was designed, as we want to have the server configure, build, and run outputs without needing to pass artifacts around.
Previously we had done all the builds for every configuration, then ran all the unittests for all the configurations, etc.
This required over 20GB of artifacts be passed around.


### pull-request

This section is very similar to the [main](#main-workflow) workflow, please reference that.

Notable differences:

* Doesn't publish docs

### main workflow

> Leaving for Matt to enter details


### manual workflow

The manual workflow allows for more configurations to be tested and the flexibility to test unique combinations.
Should a new parameter be added it will need to be added to the `on.workflow_dispathc.inputs` section.
Currently we have inputs of type `options` which will yield a dropdown and `boolean` which will yield a toggle box. There is a third type GitHub supports which is a `string` that we don't use on purpose.

Currently the default build is always run, and like the [main](#main-workflow) and [pull-request](#pull-request) workflows the other builds depend on it. The difference is that each of the secondary build configurations can be enabled/disabled. By default none of the secondary builds are enabled. The code that enabled this is shown in the [Enablable Build](#enablable-build)

![manual_workflow_options](./images/Github-Users-Guide-to-OpenFHE-CI-CD/manual_workflow_options.png)


#### Enablable Build

The code that allows the individual builds are a combination of the boolean inputs and an `if` in the *jobs*.
See the example below for the **debug_mb2**

*input section*
```yml
debug_mb2:
        description: 'Run debug_mb2'
        type: boolean
        required: true
        default: 'false'
```
The `type` key defines this input to be a checkbox, true or false, and the `default` unchecks/disables this by default.
This key itself, `debug_mb2`, will be what is used later to enable/disable the job to run.

*job section*
```yml
debug_mb2:
    needs: default
    if: ${{ github.event.inputs.debug_mb2 == 'true' }}
    runs-on: [self-hosted, Linux, X64]
    env:
```
The `needs` key, first line in the *debug_mb2* job, is to create a dependancy on the default, thus this will run after the default configuration completes.
The `if` key, second line, is where we conditionally run the job, this logic uses the input parameter `debug_mb2` and skips the rest of this second if it is false.


#### Compiler Selection

Selecting the compiler is a bit convoluted, the JSON syntax is used to create a map between compilers and the cmake options to use the compiler selected.
This map uses the `workflow_dispatch.inputs.compiler.options` as the key, and the cmake equivalent option as the value.

> NOTE - This are linked by the definition of **COMPILERS_MAP** in the jobs and therefore modifying the input will require modification of all *env.COMPILERS_MAP*

Because we want to support many compilers and versions we will need to expose more pairs in the future.
For now the key things to understand is the map and how it's used.

Below is how we've created the map, we use JSON syntax in the yml and do so on multiple lines with `>-` operator.
```yml
COMPILERS_MAP: >-
{
    "GCC"   : "-DCMAKE_CXX_COMPILER=/usr/bin/g++-9 -DCMAKE_C_COMPILER=/usr/bin/gcc-9",
    "CLANG" : "-DCMAKE_CXX_COMPILER=/usr/bin/clang++-10 -DCMAKE_C_COMPILER=/usr/bin/clang-10"
}
```

Below is a snippet to parse the cmake options from the selected compiler input
```yml
cmake_args: ${{ fromJson(env.COMPILERS_MAP)[github.event.inputs.compiler] }}
```

> Note - this can't be done in the [.github/actions/default_builder/action.yml][1], access to the `fromJson` function isn't available in that scope.


### Modifying or Adding New Workflows

When developing a new workflow it is required that the *Default Branch* be set to whatever your development branch is to expose the workflows, and thus reverted on completetion.
This can be done by navigating to the repository's `Settings > Branches` and selecting a new *Default Branch* as shown below.

![switch_default_branch_diagram](./images/Github-Developers-Guide-to-OpenFHE-CI-CD/switch_default_branch_diagram.png)

When modifying an existing workflow there are a few approaches for testing your changes.
If the changes are to [pull-request](#pull-request) as soon as a pull-request is generated.


Setup GitHub Actions Runner
---------------------------

### Setup Linux Server for OpenFHE

OpenFHE 
To see how to setup *[linux_platform_packages.sh][4]* in the repository, or run it on your linux platform.

**Note** - this is for an Ubuntu 20.04 distribution.

### Launch an EC2 Instance using AWS CLI

```
aws ec2 run-instances \
    --image-id <AMI-Id> \
    --count 1 \
    --instance-type <EC2-Type> \
    --key-name <Key-Pair-Name> \
    --subnet-id <Subnet> \
    --security-group-ids <Security-Group-ID>
    --user-data file://user-data.txt
```

This will create an EC2 instance.


### Configure the EC2 Instance as GitHub Actions Runner

Refer this documentation, [adding-self-hosted-runners][2], on how to self-hosted runner to a repository.
Below is an image of how to verify that a self-hosted runner is linked to the repository.

![github_add_self_hosted_server](./images/Github-Developers-Guide-to-OpenFHE-CI-CD/github_add_self_hosted_server.png)


<!-- References -->
[1]: https://github.com/openfheorg/openfhe-temp/blob/main/.github/actions/default_builder/action.yml
[2]: https://docs.github.com/en/actions/hosting-your-own-runners/adding-self-hosted-runners
[3]: https://github.com/openfheorg/openfhe-temp/blob/main/.github/workflows/custom.yml
[4]: https://github.com/openfheorg/openfhe-temp/blob/main/scripts/setup/linux_platform_packages.sh
