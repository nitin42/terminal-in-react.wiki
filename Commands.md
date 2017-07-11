# Basic Usage

The basic usage of commands looks like this:

```jsx
commands={{
  somecmd: () => { // do some function },
}}
```

# Rendering a result
If you return a string or react element from your command it will be rendered ie

```jsx
commands={{
  somestring: () => { return 'some string to render'; },
  someelement: () => { return <span>some element</span>; }
}}
```

# Command Api (argz, printLine, runCommand)

 - ***argz***: an array of the input separated by spaces.
 - ***printLine***: a method to print output
 - **runCommand***

## `argz`an array of the input separated by spaces
So for an input of `echo hello world` the arguments would be ['echo', 'hello', 'world'] this is in effect to
simulate node's `process.argz`.

```jsx
commands={{
  sum: (argz) => {
    return args.slice(1).reduce((sum, val) => (sum + val), 0);
  },
}}
```

## `printLine`
This function is used to print an output. This is very useful if you command is async.

```jsx
commands={{
  fetch: (argz, printLine) => {
    fetch(args.slice(1).join(' '))
     .then(res => res.json())
     .then(res => printLine(res))
     .catch(err => printLine(err));
  },
}}
```

## 

