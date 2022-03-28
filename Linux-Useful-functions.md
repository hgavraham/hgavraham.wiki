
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
> [Source](https://www.linuxtechi.com/define-use-functions-linux-shell-script/)


***
# Searching

### Serach current directory
```
function search {
      find . -name $1
 }
```
Let us search directory namely dir4 using below command:
```
 $ search dir4
```
When you execute above command, it will generate following output:
```
 ./dir1/dir2/dir3/dir4
```

***
# General

### digital clock
```
 function digital_clock {
            clear
            while [ 1 ]
            do
                  date +'%T'
                  sleep 1
                  clear
            done
 }
```

***

# Adding the function to the terminal

Option 1:

run it in the terminal

Option 2

copy the function to some script file named function.sh
```
#! bin/bash
function your_function{
    echo "Hello From function"
}
```
and run 
```
$ source function.sh
```