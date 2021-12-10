GitHub Actions and Workflows
============================

The [GitHub Documentation](https://docs.github.com/en/actions) is the best resource for syntax, feature detail, and abilities of the CI/CD.

actions
-------

GitHub Actions are used to create function like abilities to the CI/CD. Thus reducing the scripting, lines of code, and complexity of the [workflows](#workflows).
The first section of the [action.yml](actions/default_builder/action.yml) is to introduce the input arguments:

- **[module_name](#module_name)**
- **[cmake_args](#cmake_args)**
- **native_backend**
- **run_benchmark**
- **run_tcm**
- **run_extras**

### Adding New Parameters

To add new parameters to the 

### inputs

#### module_name

This is used as a prefix for the stages of the build

workflows
---------

### main workflow



### manual workflow

The manual workflow allows for more configurations to be tested and the flexibility to test unique combinations.
Should a new parameter be added it will need to be added to the `on.workflow_dispathc.inputs` section.
Currently we have inputs of type `options` which will yield a dropdown and `boolean` which will yield a toggle box. There is a third type GitHub supports which is a `string` that we don't use on purpose.

Currently the default build is always run, and like the [main](#main-workflow) and [pull-request](#pull-request) workflows the other builds depend on it. The difference is that each of the secondary build configurations can be enabled/disabled. By default none of the secondary builds are enabled. The code that enabled this is shown in the [Enablable Build](#enablable-build)

![manual_workflow_options](images/manual_workflow_options.png)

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

### pull-request

This section is very similar to the [main](#main-workflow) workflow, please reference that.

Notable differences:

* Doesn't publish docs


