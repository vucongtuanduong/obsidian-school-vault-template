---
cssclasses:
  - hide_properties
  - dashboard
tags:
  - homepage
---
```search-bar
show bookmarked files
```

>[!multi-column]
>
>>[!summary]+ REMINDERS
>>```tasks
>>not done
>>description includes #R 
>>hide tags
>>hide backlink button
>>hide edit button
>>```
>>Alternatively, you can get rid of the tasks query and simply write your reminders on the homepage directly.
>
>>[!summary]+ DAILY REVISION
>>- [ ] Create Daily note 🔁 every day
>>- [ ] Type in your task and then “re” and the Tasks setting of ‘recurring’ along with an emoji should come up. Every time you check the task a new one will be made every day or every week.

<hr>

## Schoolwork
>[!multi-column]
>
>>[!danger]+ Urgent Tasks
>>```tasks
>>not done
>>path includes /2026 TO-DO
>>description includes #A
>>hide edit button
>>hide tags
>>```
>
>>[!warning]+ To Do Soon
>> ```tasks
>> not done
>> path includes /2026 TO-DO
>> description includes #B 
>> hide edit button
>> hide tags
>> ```
>
>>[!todo|right-small]+ Sidelined
>> ```tasks
>> not done
>> path includes /2026 TO-DO
>> description includes #C 
>> hide edit button
>> hide tags
>> ```


<hr>

# [[02 Folder|HOMEPAGE EXPLANATION]]

- HOMEPAGE EXPLANATION
	- [[Homepage explanation]]
	- [[Note 2]]

- HEADING 2
	- [[Etc]]
	- [[Etc]]

- HEADING 3
	- [[Note 4]]

<hr>

# [[03 Folder]]

- HEADING
    - [[Note]]
- HEADING
	- [[Note]]


<hr>

```dataview
TABLE dateformat(file.mtime,"DD - HH:mm") AS "Last modified", file.folder AS "Folder"
FROM ""
and -"z_templates"
and -#homepage
and -"z_daily notes"
and -"z_technical"
and -"z_attachments"
SORT file.mtime DESC
LIMIT 5
```