Writing a new language handler is easy. Just use this template:

```javascript
(function(filename, counter) {
  var getCompileScript = function(filename, counter) {
    var script = "cd stage/" + counter + "\n"
               + "your-command-for-compiling-the-file-goes-here 2>err.txt\n"
               + "exit 0";
    return script;
  };

  var getRunScript = function(filename, time, counter) {
    var script = "cd stage/" + counter + "\n"
               + "ulimit -Sv 50000000\n"
               + "ulimit -St " + time + "\n"
               + "fakechroot your-command-for-executing-the-file-goes-here <in.txt 1>tmp.txt 2>err.txt\n"
               + "exit 0";
    return script;
  };

  module.exports.getCompileScript = getCompileScript;
  module.exports.getRunScript = getRunScript;
})();
```

Put it in `languages` folder and add a corresponding entry to `config.json`.