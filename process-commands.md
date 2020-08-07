**Show top processes by cpu and memory**

```top```

```ps aux | sort -nrk 3,3 | head -n 5```

<br>To view the constant update<br> 
```watch "ps aux | sort -nrk 3,3 | head -n 5"```