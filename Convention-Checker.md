# WARNING: I DO NOT RECOMMEND YOU USE THIS OR THE MICROSOFT CONVENTIONS AT ALL

# The convention checker

The ConventionChecker is a class in the namespace SupaStuff.util.
It can be used to check that an assembly's files all follow the microsoft coding convention.
To use it, make a new ConventionChecker: `ConventionChecker checker = new ConventionChecker();`
Then, tell it to actually check an assembly!
For this example, we will be using the current assembly(the one your code belongs to), with a maximum of 1024 errors being kept at once:
`
ConventionChecker checker = new ConventionChecker();
checker.Check(Assembly.GetExecutingAssembly(),1024);
`
Then, we need to actually do something with the errors! We can do it ourself using `checker._problems`,
or we can use the builtin functions! To log them all, `checker.LogErrors();`, and to write them to a file, `checker.WriteErrors();`!