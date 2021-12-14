GitHub Actions and Workflows
============================

The [GitHub Documentation](https://docs.github.com/en/actions) is the best resource for syntax, feature detail, and abilities of the CI/CD.

actions
-------

GitHub Actions are used to create function like abilities to the CI/CD. Thus reducing the scripting, lines of code, and complexity of the [workflows](#workflows).
The first section of the [.github/actions/default_builder/action.yml][1] is to introduce the input arguments:

- **[module_name](#module_name)**
- **[cmake_args](#cmake_args)**
- **[native_backend](#native_backend)**
- **[run_benchmark](#run_benchmark)**
- **[run_tcm](#run_tcm)**
- **[run_extras](#run_extras)**

### Adding New Parameters

To add new parameters to the default_builder action editing the [.github/actions/default_builder/action.yml][1]

### inputs

#### module_name

This is used as a prefix for the stages of the build

### cmake_args

This will be a list of all the options and cmake variables to set. This can be used to override any previous set values.

### native_backend

This defines what the repository uses for the basic word size, 32 | 64 | 128, it will be given in the integer format.
CMake options NATIVE_SIZE will recieve this value and pass this into the C++ preprocessor.

### run_benchmark

This input enables the entire benchmark step, if this input is not passed in the build will skip the benchmark step. 

> ⚠ WARNING - This step is the most time consuming.

### run_tcm

TC malloc requires cmake arguments to be added and to also run a prerequiste make command `make tcm`, this input enables these requirements.

### run_extras
workflows
---------

When developing a new workflow it is required that the *Default Branch* be set to whatever your development branch is to expose the workflows, and thus reverted on completetion.
This can be done by navigating to the repository's `Settings > Branches` and selecting a new *Default Branch* as shown below.

![switch_default_branch_diagram](./images/switch_default_branch_diagram.png)

### main workflow

> Leaving for Matt to enter details

### manual workflow

The manual workflow allows for more configurations to be tested and the flexibility to test unique combinations.
Should a new parameter be added it will need to be added to the `on.workflow_dispathc.inputs` section.
Currently we have inputs of type `options` which will yield a dropdown and `boolean` which will yield a toggle box. There is a third type GitHub supports which is a `string` that we don't use on purpose.

Currently the default build is always run, and like the [main](#main-workflow) and [pull-request](#pull-request) workflows the other builds depend on it. The difference is that each of the secondary build configurations can be enabled/disabled. By default none of the secondary builds are enabled. The code that enabled this is shown in the [Enablable Build](#enablable-build)

![manual_workflow_options](./images/manual_workflow_options.png)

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

### pull-request

This section is very similar to the [main](#main-workflow) workflow, please reference that.

Notable differences:

* Doesn't publish docs

AWS Server Setup
----------------

# Setup GitHub Actions Runner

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

Refer this documentation on how to self-hosted runner to a repository:
https://docs.github.com/en/actions/hosting-your-own-runners/adding-self-hosted-runners

*Commands to setup a new server*

```bash
#!/bin/bash

update
sudo apt update

# install cmake
sudo apt install cmake=3.16.3-1ubuntu1

# install required packages
sudo apt-get install -y build-essential
sudo apt-get install -y autoconf
sudo apt-get install -y libntl-dev
sudo apt-get install -y libgmp-dev
sudo apt-get install -y libtool

# install clang
sudo apt-get install -y clang-10 

# Install optional extra compilers for manual pipeline
sudo apt-get install -y g++-11 g++-10 clang-9 clang-11

# for documentation
sudo apt-get install doxygen -y
sudo apt-get install graphviz -y

# install required packages for NTL & GMP can be done with the script in OpenFHE 
# repo/scripts/setup/NTL_and_GMP_install.sh
sudo apt-get install -y curl tar lzip
```

<!-- References -->
[1]: https://github.com/openfheorg/openfhe-temp/blob/main/.github/actions/default_builder/action.yml
