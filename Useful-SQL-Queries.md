This assumes [vanilla Ozone postgres schema](https://github.com/bluesky-social/atproto/tree/main/packages/ozone/src/db/schema).  
Column names are sometimes double-quoted as advised [here](https://stackoverflow.com/a/37912301/210102).  
Some are ${\color{green}public}$ info, others should be kept ${\color{red}private}$ to protect moderators.

### ${\color{green}Approximate}$ ${\color{green}Backlog}$
Any target that is not most recently showing as _Acknowledge_ or _ResolveAppeal_  
```
select count(*)  
from (  
  select distinct on ("subjectCid") *  
  from moderation_event  
  order by "subjectCid", "createdAt" desc  
)  x  
where (x.action <> 'tools.ozone.moderation.defs#modEventResolveAppeal' AND  
  x.action <> 'tools.ozone.moderation.defs#modEventAcknowledge');
```

### ${\color{green}Action}$ ${\color{green}Summary}$
Count of each action performed  
```
select count(*), action from moderation_event group by action;
```

### ${\color{green}Action}$ ${\color{green}Most reported}$
Accounts with most reports
```
SELECT "subjectDid", count(*) as reports FROM moderation_event
  WHERE action = 'tools.ozone.moderation.defs#modEventReport'
  GROUP BY "subjectDid"
  ORDER BY reports DESC;
```

### ${\color{red}Moderators}$
DID of each moderator who 'resolved' a moderation workflow
```
select distinct "createdBy" from moderation_event where
 (action = 'tools.ozone.moderation.defs#modEventResolveAppeal' OR 
  action = 'tools.ozone.moderation.defs#modEventAcknowledge');
```