This app is for students of Computer Science at University of Wrocław.
Main purpose of app is to access [[Fereol]] system.

## Projects structure

* [IIUWr](https://github.com/lion92pl/IIUWr/tree/dev/IIUWr/IIUWr) - main app (UWP)
* [ViewModelInterfaces](https://github.com/lion92pl/IIUWr/tree/dev/IIUWr/ViewModelInterfaces) - interfaces for ViewModels (used for x:Bind)
* Fereol - access layer for [[Fereol]] system
 * [Interface](https://github.com/lion92pl/IIUWr/tree/dev/IIUWr/Fereol/Interface) - abstraction layer for communication with Fereol
 * [Common](https://github.com/lion92pl/IIUWr/tree/dev/IIUWr/Fereol/Common) - communication layer common implementations
 * [Model](https://github.com/lion92pl/IIUWr/tree/dev/IIUWr/Fereol/Model) - models used for communication with Fereol
 * [HTMLParsing](https://github.com/lion92pl/IIUWr/tree/dev/IIUWr/Fereol/HTMLParsing) - communication layer based on parsing HTML using regular expressions

[[NuGet packages used in this application|NuGet packages]]