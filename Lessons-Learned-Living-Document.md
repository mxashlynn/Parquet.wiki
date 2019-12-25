# These are some lessons learned during the course of the project's development:

* As of .Net Core 2.2, the System.Console class does not offer a robust means of interacting with terminals on MacOS or Linux.  For this reason, the decision was made to forgo a textmode library runner for the time being and focus on building graphical tools.

* Because of the timing problems inherent in calling methods defined in child classes from parent classes in C#, there is no clean or simple way to ensure in an abstract class that all children classes implement a particular named, field-like, unchanging, readonly value that is defined in the children classes AND can be relied on in the parent’s constructor.  For this reason, the parquet classes that inherit from ParquetParent pass constant values needed for runtime ID validation to their base class as part of their Constructor.

* Because there may be at least as many items as parquets the ItemID range has been defined using reflection to determine the amount of space in the parquet ranges.

* Visual Studio 2019 seems to occasionally not run unit tests as expected, instead reporting old results stored in the cache.  Clearing the cache folder does the trick.  This post explains how clearing the test cache can be made a part of the project Clean build step:  https://blogs.msdn.microsoft.com/ploeh/2006/07/13/cleaning-away-the-testresults-folder/

* I considered merging MapSpace with BeingLocation because they are nearly the same thing, but in this case the domains where they are used are so distinct it seemed wiser to reflect in their comments where and how they are used.  This decision can easily be changed down the road if the domains do end up overlapping.
