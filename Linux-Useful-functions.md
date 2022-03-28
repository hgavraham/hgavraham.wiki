
# Logs
### Linux function for logger (log)
```bash
function log_msg {
        echo "[`date '+ %F %T'` ]: $@"
 }
```
Let us execute this function:
```bash
 $ log_msg "This is sample log message"
```
When you execute this function, it will generate following output:
```bash
 [ 2018-08-16 19:56:34 ]: This is sample log message
```
> [Source](https://www.linuxtechi.com/define-use-functions-linux-shell-script/)


***

# Searching

### Serach current directory
```bash
function search {
      find . -name $1
 }
```
Let us search directory namely dir4 using below command:
```bash
 $ search dir4
```
When you execute above command, it will generate following output:
```bash
 ./dir1/dir2/dir3/dir4
```
> [Source](https://www.linuxtechi.com/define-use-functions-linux-shell-script/)

***
# General

### digital clock
```bash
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
> [Source](https://www.linuxtechi.com/define-use-functions-linux-shell-script/)


### Network Mask Prefix to Suffix function converter (pts) - Linux
```bash
pts () {
    #echo "Prefix to Subnet converter"
    suffix=("0" "128" "192" "224" "240" "248" "252" "254" "255" )
    module=$(bc <<< "$1 % 8")
    #echo "check0-8"
    if [[ "$1" -ge "0" ]] && [[ "$1" -le "7" ]]; then sn=${suffix[$module]} ; sn="$sn.0.0.0" ; echo $sn ; fi
    #echo "check9-16"
    if [[ "$1" -ge "8" ]] && [[ "$1" -le "15" ]]; then sn=${suffix[$module]} ; sn="255.$sn.0.0" ; echo $sn ; fi
    #echo "check17-24"
    if [[ "$1" -ge "16" ]] && [[ "$1" -le "23" ]];  then sn=${suffix[$module]} ; sn="255.255.$sn.0" ; echo $sn ; fi
    #echo "check25-31"
    if [[ "$1" -ge "24" ]] && [[ "$1" -le "31" ]]; then  sn=${suffix[$module]} ; sn="255.255.255.$sn" ; echo $sn ; fi
    #echo "check31"
    if [[ "$1" -eq "32" ]]; then  sn="255.255.255.255" ; echo $sn ; fi
    #test the function
    #for((i=1 ; i<=32 ; i++)); do echo $i ;  pts $i ; done
}
```


*** 
# Adding/Removing functions to the terminal

Option 1: <br>
run it in the terminal... <br>
Option 2:<br>
copy the function to some script file named function.sh
```bash
#! bin/bash
function your_function{
    echo "Hello From function"
}
```
and run 
```bash
$ source function.sh
```


#### To watch the function after you insert it to terminl
```bash
type pts
```
OR
```bash
typeset -f | grep 'pts ()' -A28
```
OR
```bash
declare | grep 'pts ()' -A28
```

#### To save the function for every time you open the terminal (and after restart)
```bash
vi .bash_profile
```
OR
```bash
vi .profile
```
#### to remove the function from your bash
```bash
unset -f pts
```