# Linux Useful functions 
***

# Logs
### Linux function for logger (log)
```
function log_msg {
        echo "[`date '+ %F %T'` ]: $@"
 }
```
Let us execute this function:
```
 $ log_msg "This is sample log message"
```
When you execute this function, it will generate following output:
```
 [ 2018-08-16 19:56:34 ]: This is sample log message
```

***