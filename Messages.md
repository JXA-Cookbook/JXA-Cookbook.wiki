<div align=right><kbd><strong>
    <a href="Keynote">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="System-Events">next →</a>
</strong></kbd></div>

Sign in and out of accounts
---------------------------

Use the `logIn()` and `logOut()` methods on service objects. Iterate through the `services` key on the `Application('Messages')` instance then use the `name()` method on each service. Note that this will not work well if you have services with the same name.

This is a shell script that can log in or out of a service name. Usage: `./thescript 'Service Name' out` or `in` to log in.

```javascript
#!/usr/bin/osascript -l JavaScript
ObjC.import('stdlib')
ObjC.import('Foundation')

var i, len
var args = $.NSProcessInfo.processInfo.arguments // NSArray
var lastArg = ObjC.unwrap(args.lastObject).toLowerCase() // -[args lastObject]
var serviceName = ObjC.unwrap(args.objectAtIndex(args.count - 2)) // -[args objectAtindex:[args count] - 2]

// There should always be at least 5 arguments: osascript, -l, JavaScript, NAME_OF_SERVICE, out/in
if (args.count < 5 || (lastArg !== 'out' && lastArg !== 'in')) {
    console.log('Usage: ' + ObjC.unwrap(args.firstObject) + ' NAME_OF_SERVICE "out|in"')
    $.exit(1)
}

var app = Application('Messages')
var service
for (i = 0, len = app.services.length; i < len; i++) {
    if (app.services[i].name() === serviceName) {
        service = app.services[i]
        break
    }
}

if (!service) {
    console.log('Service with name "' + serviceName + '" not found')
    $.exit(1)
}
if (lastArg === 'out') {
    service.logOut()
}
else {
    service.logIn()
}

// Suppress last result output
$.exit(0)
```

<div align=right><kbd><strong>
    <a href="iTunes">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="System-Events">next →</a>
</strong></kbd></div>