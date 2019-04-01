# These are lessons learned during the course of the project's development:

* As of .Net Core 2.2, the System.Console class does not offer a robust means of interacting with terminals on MacOS or Linux.  For this reason, the decision was made to forgo a textmode library runner for the time being and focus on building tools in or alongside Unity.

* Because of the timing problems inherent in calling methods defined in child classes from parent classes in C#, there is no clean or simple way to ensure in an abstract class that all children classes implement a particular named, field-like, unchanging, readonly value that is defined in the children classes AND can be relied on in the parent’s constructor.  For this reason, the parquet classes that inherit from ParquetParent pass constant values needed for runtime ID validation to their base class as part of their Constructor.
