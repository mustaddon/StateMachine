# FluentStateMachine.MediatR

[![NuGet](https://img.shields.io/nuget/v/FluentStateMachine.MediatR.svg)](https://www.nuget.org/packages/FluentStateMachine.MediatR)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/mustaddon/StateMachine/blob/master/LICENSE)

Finite-state machine (FSM) with a fluent interface and MediatR compatibility.


### Example
```C#
var services = new ServiceCollection()
    // REQUIRED: register FSM services
    .AddFsm(cfg => cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly()))
    .AddMediatR(cfg =>
    {
        cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly());
        // REQUIRED: add FSM behavior
        cfg.AddFsmBehavior();
    })
    .BuildServiceProvider();


var mediator = services.GetRequiredService<MediatR.IMediator>();

var response = await mediator.Send(new MediatorRequest1 { MyEntityId = 7 });
```

### Define IStateMachine factory
```C#
public class ExampleFactory : IFsmFactory<ExampleFactoryRequest>
{
    public async Task<IStateMachine> Create(ExampleFactoryRequest request, CancellationToken cancellationToken)
    {
        // get entity from storage
        var entity = await MockEntityStore.GetEntityById(request.MyEntityId);

        // build IStateMachine for the entity
        return new FsmBuilder<States, Type>(entity.State)
            // update entity state on change
            .OnEnter(x => entity.State = x.State) 

            .State(States.S1)
                .On<MediatorRequest1>().JumpTo(States.S2)

            .State(States.S2)
                .OnEnter(x => Console.WriteLine($"{x.Event.Name}: Final state !!!"))
                .On<MediatorRequest2, string>().Execute(x => "some result")

            .Build();
    }
}
```
[The full code example can be found here...](https://github.com/mustaddon/StateMachine/blob/master/Examples/Example.ConsoleApp/MediatorExample.cs)


### Concept
<!-- ![](https://raw.githubusercontent.com/mustaddon/StateMachine/master/FluentStateMachine.MediatR/dgrm.png) -->
[<img src="https://raw.githubusercontent.com/mustaddon/StateMachine/master/FluentStateMachine.MediatR/dgrm.png" width="400" />](https://app.dgrm.net/?u=https://raw.githubusercontent.com/mustaddon/StateMachine/master/FluentStateMachine.MediatR/dgrm.png)
