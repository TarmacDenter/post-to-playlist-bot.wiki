# Architecture Mind Map

## Things

Generally there are a few entities that will need to be categorized by their usage. 

### Tasks 

Tasks are `EitherAsyncs<ApplicationError | [thisDomain]Error, someResult>`. All tasks are inherently lazy, so any typings should
be `(dto: someDto) => EitherAsync<someErrorUnion, someResult>`. This allows for chaining of tasks like `someTask(dto).chain(someOtherTask).run()`

### Task Roots

Tasks can have multiple dependencies that the task itself should be agnostic about it's implementation. Any IO should be passed into a "context root" or "task env". This allows for easy testing and deterministic behavior at compile time. 

A task can be typed as `type GetThingTask = (id: string) => EitherAsync<ErrorType, Thing>`

The task itself could be something like ..

```
type TaskEnv = {
  getService: ATypedService,
  logger: ALogger
}

const taskRoot = (env: TaskEnv): GetThingTask => (id: string) => EitherAsync(async ctx => {... do stuff with the env dependencies })
```

Since some dependencies may be async, and some may be "poor man's FP singleton" (see CacheIO monad), the roots should be constructed with the 
dependencies via an async factory that assembles the dependencies. The key takeaway is that tasks with composable services should push their IO dependencies out as injectables to be assembled at runtime in a similar way as a DI container.

### Use Cases / Commands

The modules should be arranged in a "screaming architecture" style according to their use case domain. All use cases should use the Task/Task Root dependency injection, but the use case functions should always take a DTO as the param, that is validated with a Codec. Since modules can rely on service Ports (abstract dependency), and not the other way around, the use cases / commands should have controllers that are similar to the Task Roots, but have a RootEnv -> IO -> DTO -> UseCase / Task -> ErrDomainResult | DomainResult -> Presenter -> IO 



