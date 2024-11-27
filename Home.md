# Patterns

* Repository
* Fail Fast
* Specification Pattern
* Return Early
* Short-circuiting to avoid if-else
```
  bool hasProjectDto = context.ActionArguments.TryGetValue("projectDTO", out var projectDtoObject);
  bool isProjectUpdateDto = projectDtoObject is ProjectUpdateDTO;
  bool isValidProjectDto = hasProjectDto && isProjectUpdateDto;
```

# Services

- [Auth](#auth)
- [Projects](#projects)
- [Users](#users)

## Auth

- [Responsibility](#auth_responsibility)
- [Communication](#auth_communication)
- [Stacks](#auth_stacks)
- [Arch](#auth_arch)

### Responsibility
Content for the Responsibility section of Auth.

### Communication
Content for the Communication section of Auth.

### Stacks
Content for the Stacks section of Auth.

### Arch
Content for the Architecture section of Auth.

## Projects
Content for the Projects section.

## Users
Content for the Users section.
