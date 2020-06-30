##### # Tell Ubuntu to use Local Time 
```
timedatectl set-local-rtc 1 --adjust-system-clock
```

##### # Force Git to always use SSH
```
git config --global url."git@github.com:".insteadOf "https://github.com/"
```