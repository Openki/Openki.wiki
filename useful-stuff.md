## working with mongo-db

- reset db: `$ meteor reset && meteor --settings settings.dev.json`
- you might use some mongo-db-UI. We use [robomongo](https://robomongo.org/) regularly.
- Ctrl-M shows the Minimongo of the client (we use package [mongol](https://github.com/msavin/Mongol))

##### Mongo-shell
`meteor mongo`  
`db.users.find({username:'greg'}).pretty()`


## find bugs
- chrome often works better than firefox

##### Patch to show actual template exceptions

```
diff --git packages/spacebars/spacebars-runtime.js packages/spacebars/spacebars-runtime.js
index c79b1fc..413e29d 100644
--- packages/spacebars/spacebars-runtime.js
+++ packages/spacebars/spacebars-runtime.js
@@ -131,8 +131,12 @@ Spacebars.call = function (value/*, args*/) {
       var arg = arguments[i];
       newArgs[i-1] = (typeof arg === 'function' ? arg() : arg);
     }
-
-    return value.apply(null, newArgs);
+       try {
+               return value.apply(null, newArgs);
+       } catch (shit) {
+               console.log(shit)
+       }
+       return null
   } else {
     if (arguments.length > 1)
       throw new Error("Can't call non-function: " + value);
```
