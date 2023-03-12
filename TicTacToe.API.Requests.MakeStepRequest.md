#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Requests](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Requests)

## MakeStepRequest Class

Make Step Request

```csharp
public class MakeStepRequest :
System.IEquatable<TicTacToe.API.Requests.MakeStepRequest>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MakeStepRequest

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[MakeStepRequest](TicTacToe.API.Requests.MakeStepRequest.md 'TicTacToe.API.Requests.MakeStepRequest')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')
### Constructors

<a name='TicTacToe.API.Requests.MakeStepRequest.MakeStepRequest(TicTacToe.API.BLL.Models.Step)'></a>

## MakeStepRequest(Step) Constructor

Make Step Request

```csharp
public MakeStepRequest(TicTacToe.API.BLL.Models.Step Step);
```
#### Parameters

<a name='TicTacToe.API.Requests.MakeStepRequest.MakeStepRequest(TicTacToe.API.BLL.Models.Step).Step'></a>

`Step` [Step](TicTacToe.API.BLL.Models.Step.md 'TicTacToe.API.BLL.Models.Step')

Information about step
### Properties

<a name='TicTacToe.API.Requests.MakeStepRequest.Step'></a>

## MakeStepRequest.Step Property

Information about step

```csharp
public TicTacToe.API.BLL.Models.Step Step { get; set; }
```

#### Property Value
[Step](TicTacToe.API.BLL.Models.Step.md 'TicTacToe.API.BLL.Models.Step')