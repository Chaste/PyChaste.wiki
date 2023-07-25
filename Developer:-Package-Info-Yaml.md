# Sections
Top-level sections in `package_info.yaml`:
* `name`
* `source_includes`
* `smart_ptr_type`
* `common_include_file`
* `template_substitutions`
* `pointer_call_policy`
* `reference_call_policy`
* `modules`

## /name
Project name. Used as a prefix for Python-importable modules.

Example:
```
name: chaste_project_PyChaste
```

This will result in modules names like `_chaste_project_PyChaste_cell_based`.

## /source_includes
List of headers to be included in all C++ wrappers.

Example:
```
source_includes:
  - <set>
  - <vector>
  - <string>
  - <map>
  - SmartPointers.hpp
  - UblasIncludes.hpp
```

## /smart_ptr_type
Default shared pointer type to be used with  PYBIND11_DECLARE_HOLDER_TYPE:

```
smart_ptr_type: boost::shared_ptr -> PYBIND11_DECLARE_HOLDER_TYPE(T, boost::shared_ptr<T>);
```

## /common_include_file
Allows supplying a wrapper_header_collection.hpp file manually.

```
common_include_file: OFF
```

## /template_substitutions
Parameters for explicitly instantiating all matching templates.

```
template_substitutions:
  - signature: <unsigned ELEMENT_DIM, unsigned SPACE_DIM>
    replacement: [[2, 2], [3, 3]]
  - signature: <unsigned DIM, unsigned DIM>
    replacement: [[2, 2], [3, 3]]
  - signature: <unsigned ELEMENT_DIM, unsigned SPACE_DIM=ELEMENT_DIM>
    replacement: [[2, 2], [3, 3]]
  - signature: <unsigned SPACE_DIM>
    replacement: [[2], [3]]
  - signature: <unsigned DIM>
    replacement: [[2], [3]]
```

## /pointer_call_policy
Default value for py::return_value_policy

```
pointer_call_policy: reference
```

## /reference_call_policy
Default value for py::return_value_policy

```
reference_call_policy: reference_internal
```

## /modules
Modules importable from Python

```
modules:
- name: core
- name: ode
- name: pde
- name: mesh
- name: cell_based
- name: tutorial
- name: visualization
```

### Sub-sections in /modules
* source_locations
* classes

### /modules/source_locations
Paths to module source files

```
modules:
- name: core
  source_locations:
  - global/src
  - io/src
  - linalg/src
```

### /modules/classes
Classes to be wrapped in module

```
modules:
- name: core
  classes:
  - name: Identifiable
  - name: PetscTools
  - name: ReplicatableVector
  - name: Timer
  - name: RelativeTo # enum
  - name: FileFinder
  - name: OutputFileHandler
  - name: ProgressReporter
  - name: RandomNumberGenerator
  - name: TimeStepper
  - name: ChasteBuildInfo
```

### Sub-sections in /modules/classes
* constructor_arg_type_excludes
* custom_generator
* excluded_methods
* excluded_variables
* name_override
* prefix_code
* source_file
* source_includes
* template_substitutions

### /modules/classes/constructor_arg_type_excludes
Constructors to exclude from class

```
modules:
- name: mesh
  classes:
  - name: VertexMesh
    constructor_arg_type_excludes: 
    - TetrahedralMesh<3, 3>
    - TetrahedralMesh<2, 2>
```

### /modules/classes/custom_generator

```
modules:
- name: cell_based
  classes:
  - name: CellsGenerator
    custom_generator: CPPWG_SOURCEROOT/projects/PyChaste/dynamic/wrapper_generators/CellsGenerator_custom.py
```

### /modules/classes/excluded_methods

```
modules:
- name: core
  classes:
  - name: PetscTools
    excluded_methods: 
    - GetWorld # MPI not wrapped here
    - Destroy # No non-const ref to PETSc types
    - ReadPetscObject
    - SetupMat
```

### /modules/classes/excluded_variables

```
modules:
- name: core
  classes:
  - name: PetscTools
    excluded_variables: 
    - MASTER_RANK # MPI not wrapped here
```

### /modules/classes/name_override

```
modules:
- name: mesh
  classes:
  - name: SharedPottsMeshGenerator
    name_override: PottsMeshGenerator
```

### /modules/classes/prefix_code

```
modules:
- name: core
  classes:
  - name: PetscTools
    prefix_code:
    - PYBIND11_MAKE_OPAQUE(Vec); 
    - PYBIND11_MAKE_OPAQUE(Mat); 
```

### /modules/classes/source_file

```
modules:
- name: core
  classes:
  - name: ChasteBuildInfo
    source_file: Version.hpp
```

### /modules/classes/source_includes

```
modules:
- name: core
  classes:
  - name: PetscTools
    source_includes:
    - <petsc/private/vecimpl.h> # forward decl
    - <petsc/private/matimpl.h> # forward decl
```

### /modules/classes/template_substitutions
Parameters for explicitly instantiating matching templates for this class.

```
modules:
- name: cell_based
  classes:
  - name: CellsGenerator
    template_substitutions:
      - signature: <class CELL_CYCLE_MODEL, unsigned DIM>
        replacement: 
        - [NoCellCycleModel, 2]
        - [NoCellCycleModel, 3]
        - [UniformCellCycleModel, 2]
        - [UniformCellCycleModel, 3]
        - [SimpleOxygenBasedCellCycleModel, 2]
        - [SimpleOxygenBasedCellCycleModel, 3]
        - [UniformG1GenerationalCellCycleModel, 2]
        - [UniformG1GenerationalCellCycleModel, 3]
        - [BiasedBernoulliTrialCellCycleModel, 2]
        - [BiasedBernoulliTrialCellCycleModel, 3]
        - [LabelDependentBernoulliTrialCellCycleModel, 2]
        - [LabelDependentBernoulliTrialCellCycleModel, 3]
```
