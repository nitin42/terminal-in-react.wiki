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

## `argz`
An array of the input separated by spaces.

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

## `runCommand`
This function is used to attempt and run another command. The input has to be a string.

```jsx
commands={{
  'type-text': (argz, printLine, runCommand) => {
    const text = argz.slice(1).join(' ');
    printLine('');
    for (let i = 0; i < text.length; i += 1) {
      setTimeout(() => {
        runCommand(`edit-line ${text.slice(0, i + 1)}`);
      }, 115 * i);
    }
  }
}}
```

# Advanced Usage
Commands allow for more configuration allowing for command line options.

```jsx
{
  somecmd: {
    method: (argz, printLine, runCommand) => {
      // run command
    },
    options: [
    ]
  }
}
```


## Options
Options are structured like so:

```javascript
{
  options: [
    {
      name: 'required',
      description: 'required',
      defaultValue: 'optional'
    }
  ]
}
```

## Method `argz`
This is the only change to the api of the command function. The `argz` option changes to an object.

The argz object will have a key for each option you describe as well as a key `_` that is an array of any text not belonging to an option.

How this would look in the scope of a command.

```jsx
commands={{
  request: {
    method: (argz, printLine) => {
      fetchum.request(false, argz.method, argz.url, JSON.parse(args.body))
        .then((res) => printLine(res));
    },
    options: [
      {
         name: 'url',
         description: 'Url to request',
         defaultValue: ''
      },
      {
         name: 'method',
         description: 'Http method to use',
         defaultValue: 'GET'
      },
      {
         name: 'body',
         description: 'Body to send',
         defaultValue: '{}'
      }
    ]
  },
}}
```

## Usage
The usage of advanced commands always gives you a `-h` and `--help` option that prints out the usage of the command.

An example is the built in `edit-line`.

```bash
> edit-line --help
  Usage: edit-line [options] 
  
  Options:
  
    -h, --help      Output usage information
    -l, --line <n>  the line you want to edit. -1 is the last line (defaults to -1)
```