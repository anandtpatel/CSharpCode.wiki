      _**Pipe and Filters**_ is architectural pattern in which an event triggers a series of processing steps on a component, transforming it uniquely on each step. in other words, we can use pipe and filters when system requires series of actions to be executed against an object.

- Each step is a called a filter component and the entire sequence of called the pipeline. 
- The filter components take a message as input, do some sort of transformation on it and then send it to the next filter component for further processing. 

**Examples**

The most common implementations of a pipe and filter architecture are 
- Unix programs where the output of one program can be linked to the output of another program.
- Processing XML via a series of XSLT transformations. 
- Compilers (lexical analysis, parsing, semantic analysis, optomization and source code generation) 
- ASP.Net Http Pipeline (Begin_Request, Authorize_Request, etc)
- Command Line piping (ps -ax | grep Finder)