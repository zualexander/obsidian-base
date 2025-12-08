#dailytodo #todolist
```dataview
TASK 
FROM #dailytodo
WHERE !completed and file.name != "{{date}}"
GROUP BY file.link
```
