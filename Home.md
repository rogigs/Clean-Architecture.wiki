# Patterns

- ### Repository
- ### Singleton

_Project example:_ Users/Infrastructure/RabbitMQConnection.cs

_Reference:_ [Refactoring Guru Singleton C#](https://refactoring.guru/design-patterns/singleton/csharp/example)

_Ps._ The class was instantiated as Lazy in order to have a delayed loading since it is not used everywhere in the system. In addition, Lazy supports multi-threading by default, meaning that even in an environment with several threads there will only be one instance of the class.

* ### The Asynchronous Initialization Pattern

_Project example:_ Clean Architecture/Users/Infrastructure/RabbitMQConnection.cs

_Reference:_ [Async OOP 2: Constructors](https://blog.stephencleary.com/2013/01/async-oop-2-constructors.html)

* ### Fail Fast

_Project example:_ Users/Application/UseCases/User/ReadUser.cs

```
   // ReadUser.cs

   internal sealed class ReadUser(IUserRepository userRepository) : IReadUser
   {
       private readonly IUserRepository _userRepository = userRepository;

       public async Task<(UserException?, User?)> ExecuteAsync(Guid userId)
       {
           try
           {
               return (null, await _userRepository.GetById(userId));
           }
           catch (Exception ex)
           {
               return (new UserException("An error occurred while getting a user.", ex), null);
           }
       }
   }
```
_Reference:_ [Try/Catch Considered Harmful](https://betterprogramming.pub/try-catch-considered-harmful-4238ddd7cd3c)
* ### DTO
* ### Specification Pattern

_Project example:_ Clean Architecture/Application/Validations/Project/ValidateUpdateProjectAttributes.cs

_Reference:_ [Specification Design Pattern](https://medium.com/@ferid.aksahin98/specification-design-pattern-210b5df70252)

_Ps._ The pattern wasn't followed in its entirety by creating a separate class, as this implementation would have added too much complexity to the simplicity of the class. But its idea of having separate validations was kept.

* ### Return Early

Project example: Users/Infrastructure/Repositories/UserRepository.cs

```
  public async Task<User?> Delete(Guid userId)
  {
      var user = await _context.Users.FindAsync(userId);

      if (user == null) return null;

      _context.Users.Remove(user);
      await _context.SaveChangesAsync();

      return user;

  }
```

* ### Short-circuiting to avoid if-else

_Project example:_ Clean Architecture/Application/Validations/Project/ValidateUpdateProjectAttributes.cs

```
  // ValidateUpdateProjectAttributes.cs

  bool hasProjectDto = context.ActionArguments.TryGetValue("projectDTO", out var projectDtoObject);
  bool isProjectUpdateDto = projectDtoObject is ProjectUpdateDTO;
  bool isValidProjectDto = hasProjectDto && isProjectUpdateDto;
```
- ### Outbox Pattern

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

# Performance

* Monitoring with Application Insights
* Rule to not return null values in response body
* Message Broker with RabbitMQ
* Asynchronous Programming

_Reference:_ https://renatogroffe.medium.com/dicas-de-performance-para-apis-rest-no-asp-net-core-f2f3c66042c8

# Queues 

_Rules:_ Retry 3 times to connection and to read/get datas in queue, durable queues

* sendUserIdToProject
* sendUserIdToProjectDLQ


