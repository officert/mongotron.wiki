![Mongotron Query Editor](https://s3.amazonaws.com/mongotron/Wiki/images/Screen+Shot+2016-02-24+at+11.29.26+PM.png)

The Mongotron Query editor is a Javascript REPL. You can type any arbitrary Javascript and it will be evaluated and the results will be displayed below the editor in the result view.

For example typing:

``` js
var helloWorld = "Hello World!";

helloWorld
```

would result in 

``` js
"Hello World"
```

## Mongo Queries

Using the [Esprima JS](https://github.com/jquery/esprima) library we are able to parse the Javascript and determine if a Mongo query is being run. In which case we'll convert the results into Key Value pairs, and property types, etc...