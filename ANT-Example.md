# Creating an `ant` like command line

## A commons-cli equivalent

In this document. we are going to describe how to create a command line by using the ls example (the example syntax has been taken from the [commons-cli documentation](https://commons.apache.org/proper/commons-cli/usage.html).
```
ant [options] [target [target2 [target3] ...]]
  Options: 
  -help                  print this message
  -projecthelp           print project help information
  -version               print the version information and exit
  -quiet                 be extra quiet
  -verbose               be extra verbose
  -debug                 print debugging information
  -emacs                 produce logging information without adornments
  -logfile <file>        use given file for log
  -logger <classname>    the class which is to perform logging
  -listener <classname>  add an instance of class as a project listener
  -buildfile <file>      use given buildfile
  -D<property>=<value>   use value for given property
  -find <file>           search for buildfile towards the root of the
                         filesystem and use it
```

The following code can be used to parse this command line with YACLP:

```java
```