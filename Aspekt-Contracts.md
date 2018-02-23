# Aspekt Contracts

## Overview
Aspekt Contracts is a light-weight contracts library, built on the Aspekt Foundation. Allowing for method contracts and invariants to be described by attributes. This removes the noisy null checks and entry/exit validation that can cloud the codes real intent and make readability harder.

## Usage
Aspekt Contract usage is quite straightforward, simply dress methods with the RequiresArgument or Invariant attribute and let the Aspekt Foundation take care of the rest.
```csharp
    class Foo
    {
        [RequiresArgument("value", typeof(int), Contract.Comparison.GreaterThan, 5)]
        void MethodNeeds5OrHigher(int value)
        {
        }

        [RequiresArgument(0,typeof(string),Contract.Comparison.EqualTo, "Seasame")]
        int Open(string argument)
        {
            return 3;
        }

        [Invariant("NeverNull",typeof(string),Contract.Target.Property,Contract.Constraint.NotNull)]
        public string IWillNeverReturnNull()
        {
            return NeverNull;
        }

        public string NeverNull { get; set; }
    }
```

### Requires Argument

RequiresArgument attribute lets you specify comparison of an argument. It uses the IComparison on the argument vs the expected value. Given that attributes only let you specify simple data types in attribute constructors it isn't possible to do comparison on user classes. 
You can also constrain the argument reference to either be null or not-null. This avoids the class if null check at the beginning of each method.

### Invariant

Invariant attribute lets you specify both comparison or constraints against _public_ fields or properties on a class. The check is done when entering and exiting the method. This is to ensure class invariants do not get violated.

_Note: Invariants only apply to public fields & properties at the moment. Update pending..._

#### Notes
1) Invariant attributes should live at the class level. So I am working on Aspekt Foundation to support class level attributes
2) Invariant attributes should support non-public fields as well.
3) Working on a Returns attribute, but this involves work in Aspekt Foundation