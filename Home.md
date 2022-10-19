# THE WIKI IS A WORK IN PROGRESS

# Warning: EVERYTHING IN HERE IS SUBJECT TO CHANGE, BY NAME OR BY FUNCTION

# Supastuff: Then and Now

A while ago, I started working on a project called supastuff. It was then in a few modules, mainly because I wanted some to allow unity functions, and others to not, although since the .NET core JIT compiles, it wont try to compile unity specific functions until they are called. At this point, I had only one module, SupaStuff.Net, and the core module, SupaStuff.Core. So I scrapped them both and combined them, renaming some functions, and adding other commonly used functions. This was the result.

# Networking

The bulk of the effort put into this project was through SupaStuff.Net, the parent namespace for all things networking.
This is also the only module available before this library was created. Do note that it has changed a lot and will continue to change a lot.
To get started using it in your own project, visit [Here](Introduction-to-SupaStuff-Networking)
To learn more about how it works, visit [Here](SupaStuff-Networking-How-It-Works)

# Convention Checker

This is a simple file to make sure your project roughly abides by the rules Microsoft set. Almost no one uses these rules, and the Convention Checker doesn't work flawlessly, so I don't recommend you use it.
If despite this warning you still want to use it, check out [Convention Checker](Convention-Checker)/