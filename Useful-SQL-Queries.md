This assumes [vanilla Ozone postgres schema](https://github.com/bluesky-social/atproto/tree/main/packages/ozone/src/db/schema).  
Column names are sometimes double-quoted as advised [here](https://stackoverflow.com/a/37912301/210102).
Some are public info, others should be kept private to protect moderators.

### Approximate Backlog
<span style="color: green">**Public**</span>  
**$${\color{green}Public}$$**  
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

### Action Summary
**<span style="color: green">Public</span>**  
Count of each action performed  
```
select count(*), action from moderation_event group by action;
```

### Moderators
**<span style="color: red">Private</span>**  
DIDs of each moderator who 'resolved' a moderation workflow
```
select distinct "createdBy" from moderation_event where
 (action = 'tools.ozone.moderation.defs#modEventResolveAppeal' OR 
  action = 'tools.ozone.moderation.defs#modEventAcknowledge');
```