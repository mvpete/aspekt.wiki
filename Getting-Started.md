# Getting Started

Getting going with [ASPeKT] is easy. All you need to do is add the NuGet package, and start coding. Once you've added the NuGet reference, a post build step will be added so that your project is automatically bootstrapped post build.

# Basic Usage

To take some first steps, let's solve the canonical Cross Cutting Concern [CCC], logging. Say you want to have methods that log entry and exit to the command line. It's very easy.

```` csharp