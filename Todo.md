1.) Get build process to  handle creating and publishing NPM package and separate out the generated code from the source. That way we only have to have the TS files in source control.

2.) Make use of Utilities to expose out the various Utility types. That way they can be referenced by using the following syntax: Utilities.string.IsNull(arg)

3.) Create list of Types to extend and the corresponding methods to be created for version 1.

4.) Build out the types and methods for release one and write corresponding unit tests for each method.

5.) Test consumption of library

6.) Finish documenting the library and how to contribute to the project.

