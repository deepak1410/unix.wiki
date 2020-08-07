**Show top processes by cpu and memory**

<br> To processes<br>
```top```

<br> Top processes in the sorted order of cpu usage<br>
```ps aux k-pcpu | head -6``` or <br>
```ps aux | sort -nrk 3,3 | head -n 5```

<br>To view the constant update<br> 
```watch "ps aux | sort -nrk 3,3 | head -n 5"```