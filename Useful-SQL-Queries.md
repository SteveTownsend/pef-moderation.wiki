This assumes [vanilla Ozone postgres schema](https://github.com/bluesky-social/atproto/tree/main/packages/ozone/src/db/schema).  
Column names are sometimes double-quoted as advised [here](https://stackoverflow.com/a/37912301/210102).  
Some are ${\color{green}public}$ info, others should be kept ${\color{red}private}$ to protect moderators.

### ${\color{green}Review}$ ${\color{green}Backlog}$
Any item _Open for Review_  
```
select count(*) from moderation_subject_status where "reviewState"='tools.ozone.moderation.defs#reviewOpen';
```

### ${\color{green}Escalation}$ ${\color{green}Backlog}$
Any item _Escalated but Unreviewed_  
```
select count(*) from moderation_subject_status where "reviewState"='tools.ozone.moderation.defs#reviewEscalated';
```

### ${\color{green}Completed}$
Completed items  
```
select count(*) from moderation_subject_status
  where "reviewState" not in ('tools.ozone.moderation.defs#reviewEscalated', 'tools.ozone.moderation.defs#reviewOpen');
```
### ${\color{green}Action}$ ${\color{green}Summary}$
Count of each action performed  
```
select count(*), action from moderation_event group by action;
```

### ${\color{green}Action}$ ${\color{green}Active\ Reports\ By \Date}$
Most recent first  
```
select
	To_date(substring("createdAt", 1, 10), 'YYYY-MM-DD') as report_date,
	count(*) as reports
from
	moderation_subject_status
where
	"reviewState" = 'tools.ozone.moderation.defs#reviewOpen'
group by
	To_date(substring("createdAt", 1, 10), 'YYYY-MM-DD')
order by
	report_date desc;
```

### ${\color{red}Most}$ ${\color{red}reported}$
Accounts with most reports
```
SELECT "did", count(*) as reports FROM moderation_subject_status
  GROUP BY "did"
  ORDER BY reports DESC;
```

### ${\color{red}Most}$ ${\color{red}reports}$ ${\color{red}unprocessed}$
Accounts with most outstanding reports
```
select "did", count(*) as pending from moderation_subject_status
  where "reviewState" in ('tools.ozone.moderation.defs#reviewOpen', 'tools.ozone.moderation.defs#reviewEscalated')
  GROUP BY "did"
  ORDER BY pending DESC;
```

### ${\color{red}Account}$ ${\color{red}reports}$ ${\color{red}unprocessed}$
Outstanding reports for one account
```
select * from moderation_subject_status
  where "reviewState" in ('tools.ozone.moderation.defs#reviewOpen', 'tools.ozone.moderation.defs#reviewEscalated') AND
  did = '{DID_GOES_HERE}';
```

### ${\color{red}Moderators}$
DID of each moderator who 'resolved' a moderation workflow
```
select distinct "createdBy" from moderation_event where
 (action = 'tools.ozone.moderation.defs#modEventResolveAppeal' OR 
  action = 'tools.ozone.moderation.defs#modEventAcknowledge');
```

### ${\color{red}Moderator}$ ${\color{red}actions}$
Count of Actions by each moderator who 'resolved' a moderation workflow
```
select count(*), "createdBy" from moderation_event where
 (action = 'tools.ozone.moderation.defs#modEventResolveAppeal' OR 
  action = 'tools.ozone.moderation.defs#modEventAcknowledge') GROUP BY "createdBy";
```

### ${\color{red}Moderator}$ ${\color{red}actions}$ ${\color{red}by}$ ${\color{red}day}$
Count of Actions by each moderator who 'resolved' a moderation workflow, per day
```
select count(*), "createdBy", DATE_TRUNC('day', cast("createdAt" as timestamp)) from moderation_event where
 (action = 'tools.ozone.moderation.defs#modEventResolveAppeal' OR 
  action = 'tools.ozone.moderation.defs#modEventAcknowledge') 
  GROUP BY "createdBy", DATE_TRUNC('day', CAST("createdAt" as timestamp))
  ORDER BY "createdBy", DATE_TRUNC('day', CAST("createdAt" as timestamp));
```

### ${\color{red}Reports}$ ${\color{red}by}$ ${\color{red}day}$
Count of Reports per day
```
select count(*), DATE_TRUNC('day', cast("createdAt" as timestamp)) from moderation_event where
 action = 'tools.ozone.moderation.defs#modEventReport'
 GROUP BY DATE_TRUNC('day', CAST("createdAt" as timestamp))
 ORDER BY DATE_TRUNC('day', CAST("createdAt" as timestamp));
```

### ${\color{red}Labels}$ ${\color{red}on}$ ${\color{red}Accounts}$
List of accounts with a particular label.  
Add `like` clause to find any match for a single label.  
Does not prove account still has label, just that it was added at some point.
```
select
	distinct("subjectDid")
from
	moderation_event me
where
	"action" = 'tools.ozone.moderation.defs#modEventLabel'
	and "subjectUri" is null
	and "createLabelVals" = 'misinformation'
	and "comment" is null;
```

### ${\color{red}Automated}$ ${\color{red}Reporters}$
List of accounts responsible for automated reports.  
```
select
	distinct("createdBy")
from
	moderation_event me
where
	(me."comment" like '%firehose_client%'
		or me."comment" like '%db_crawler%')
	and "action" = 'tools.ozone.moderation.defs#modEventReport';
```

### ${\color{red}Manual}$ ${\color{red}Reporters}$
List of accounts responsible for manual reports.  
```
select
	distinct("createdBy")
from
	moderation_event me
where
	me."comment" not like '%firehose_client%'
	and me."comment" not like '%db_crawler%'
	and "action" = 'tools.ozone.moderation.defs#modEventReport';
```

### ${\color{red}Manually}$ ${\color{red}Reported}$ ${\color{red}most}$ ${\color{red}outstanding}$
List of accounts with at least one manual reports that have the most total reports open.  
```
select
	"did",
	count(*) as pending
from
	moderation_subject_status
where
	"reviewState" in ('tools.ozone.moderation.defs#reviewOpen', 'tools.ozone.moderation.defs#reviewEscalated')
	and "did" in (
	select
		distinct("subjectDid")
	from
		moderation_event me
	where
		me."comment" not like '%firehose_client%'
		and me."comment" not like '%db_crawler%'
		and "action" = 'tools.ozone.moderation.defs#modEventReport')
group by
	"did"
order by
	pending desc;
```

### ${\color{red}Most}$ ${\color{red}Manual}$ ${\color{red}Reports}$
Accounts with the most manual reports
```
select
	mev."subjectDid",
	count(*) as manual
from
	moderation_event mev, moderation_subject_status mss 
where
		mev."comment" not like '%firehose_client%'
	and mev."comment" not like '%db_crawler%'
	and "action" = 'tools.ozone.moderation.defs#modEventReport'
	and mss.did = mev."subjectDid"
	and mev."subjectUri" = CONCAT('at://', mss.did, '/', mss."recordPath")
	and mss."reviewState" = 'tools.ozone.moderation.defs#reviewOpen'
group by
	mev."subjectDid"
order by
	manual desc;
```