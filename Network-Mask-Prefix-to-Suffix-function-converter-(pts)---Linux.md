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


#### to watch the function after you insert it to terminl
```
type pts
```
OR
```
typeset -f | grep 'pts ()' -A28
```
OR
```
declare | grep 'pts ()' -A28
```

#### to save the function for every time you open the terminal (and after restart)
```
vi .bash_profile
```
OR
```
vi .profile
```
#### to remove the function from your bash
```
unset -f pts
```