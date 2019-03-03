# Getting Started

Getting going with [ASPeKT] is easy. All you need to do is add the NuGet package, and start coding. Once you've added the NuGet reference, a post build step will be added so that your project is automatically bootstrapped post build.

# Basic Usage

To take some first steps, let's solve the canonical Cross Cutting Concern [CCC], logging. Say you want to have methods that log entry and exit to the command line. It's very easy.

```` csharp


public class ConsoleLoggedAttribute : public Aspekt.Aspect
{
        public override void OnEntry(MethodArguments args)
        {
               Console.WriteLine($"OnEntry - {args.FormattedName}");
        }

        public override void OnExit(MethodArguments args)
        {
               Console.WriteLine($"OnEntry - {args.FormattedName}");
        }

}

````

Then you can simply decorate any methods you wish to Log with the ConsoleLoggedAttribute, like so.

```` csharp


public class MyLoggableClass 
{
       [ConsoleLogged]
       public void LogThisMethod(string value)
       {
              Console.WriteLine($"You passed {value}");
       }
}

````

Now if you were to compile and run, you would see that calls to your MyLoggableClass.LogThisMethod were logged
in the Console.

# 
