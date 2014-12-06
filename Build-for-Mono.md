0) Open MonoDevelop.  
1) Create new project.  
2) Add all files from actual project directory to new project.  
3) If you want to build developer version (with embedded debugger) define compiler constant "DEV".  
4) To build for .NET 4.0 target, define compiler constant "NET40". For .NET 3.5 - "NET35". (One of those, not both).  
5) Optional, if target framework version is 4.5 or 4.5.1 (or newer), you can add compiler constant "INLINE". It's allow to inline some functions, but it is not required.  
6) ??????  
7) PROFIT!!1.  
  
But, in this case, not everything works. See this thread: [bug28](https://github.com/nilproject/NiL.JS/issues/28)  