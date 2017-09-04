How to Link.  
Usable for all [[iFrames|Frames]], our [[JSON|JSON-API]]- and [[ical|calendar-export]]-API and the [[Screen-view|Infoscreens]]  
Here we go with some query examples:

### group
- `https://openki.net/group/90aa41f3`   shows the start-page of group ASZ  
- `https://openki.net/calendar?group=90aa41f3` 
- `https://openki.net/calendar?groups=90aa41f3,07d1fd05` combine events of two groups in one calendar
when group filter is active the selected region is ignored

### venue
the location where events take place is called venue:  
`https://openki.net/calendar?venue=249znl1`  (only for events)

### region
you can allways pass a region:(use regions id to be on the save side)  
`https://openki.net/?region=Bern`  
`https://openki.net/?region=J6GDhEEvdmdSMzPPF` when Region has a Umlaut or whitespace in its name you should definitly use the id:  

<details>
  <summary> click here to see the IDs </summary>
  <p>

`J6GDhEEvdmdSMzPPF`: Zürich,  
`eK4J208d720baaLHSzHj0`: Θεσσαλονίκη,  
`wj39hF2fen4fJ20822aa`: Αθήνα,  
`Xj3EfKDQ4S1nzFo9`: Jura (BEJUNE) [ehem. "Arc Jurassien"],  
`Siifr2P7drkv66FNA`: Bern,  
`doR7JQH0jDE7Uunp3`: Frauenfeld,  
`nH6iit84MueHhnl04`: Aarhus,  
`kEu49vBsKjei0opFs`: Berlin,  
`4S3vnzFj3wjhgQzo9`: London,  
`JEhc83S4SdsJE0e`: Fribourg,  
`wvoJEz0eSerrAJ`: Winterthur  

</p>
</details>


### internal-flag
Internal courses and events (of groups / in venues) are always returned when respective group or venue filter is active. Read more: [[internal]]


### lang
you can always set language by passing `?lg=zh_TW`