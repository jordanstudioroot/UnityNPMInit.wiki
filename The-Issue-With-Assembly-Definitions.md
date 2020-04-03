# The Issue With Assembly Definitions

In order to run the Unity test suite, an assembly definition must be generated for the project under test and then referenced by the assembly definition of the test folder. So far, I have not discovered a way to get around this, since you can't reference Assembly-CSharp (where assets not associated with a .asmdef file are kept by default) directly in the test runners .asmdef and the test runner will not run without a .asmdef. This leaves me with a few options on how to proceed.

- Use a different testing suite.
- Modify unitynpminit to initialize packages so that they have a script which generates asmdef files if they don't already exist, and modifies existing asmdef files with references which reflect their dependencies using the 'dependencies' field of package.json.
- Find a way to directly reference Assembly-CSharp (not likely to happen)

At this point, the second option is being explored until a better alternative comes to light.