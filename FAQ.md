## July 14 2025

### How does labeling work?

A Linux-hosted C++ program built from this repository monitors all traffic on the [Firehose](https://docs.bsky.app/docs/advanced-guides/firehose).  
The moderation system comprises two home-brew servers running the firehose-client and near-realtime log shipping,  
and two Digital Ocean VPSs running less time-critical and resource-intensive components - Bluesky's Ozone,  
Grafana, Loki, Prometheus.  
Labeling decisions are made using a conservative mix of high-probability auto-labeling - off-site links,  
some slurs - and two-level string match auto-reporting, human-reviewed as time permits. SQL queries are used  
to find repeat offenders. The string matching rules are now numerically indexed to assist with the paper  
trail and searching, and are published in this repo at irregular intervals.  
No AI is used at this time, though full-text comprehension may be added in the future to further automate  
identification of violating content.
No AI-driven auto-labeling will be implemented, ever.

### You're doing this all wrong, why are you not doing <my-cannot-miss-idea>?  

Issues on this repo are public domain. Public mentions or DMs also work.

### I got a label, how do I appeal?
1. Use the Appeal workflow in the app or website
1. Email admin@pef-moderation.org including the account handle and preferably a brief comment to make appeal review smoother. All labeling history is recorded and accessible near-realtime, but context helps.
1. DM or mention the moderation service account on the app or website. In this case, appeal will be processed in the same venue. For confidentiality, use a different venue.  
As a one-person operation, the best SLA I can offer is "as soon as I get to it". Rarely more than a couple  
of days for appeals to sit unanswered.

### Why is my post about MAGA labeled abusive?

Some slurs are auto-labeled, the most frequent being _MAG*t_, which dehumanizes trump supporters.    
Dehumanization of a class is a pillar of genocide-enabling disinformation. Stop doing it,  
and the labels will stop.  
Only serially abusive posters get an account-level label.  

### My post got labeled even though I linked to a good account on Telegram/X/FB/..., can I appeal?

Rarely. Link labels are automated and reflect moderation service POV on the site or platform. Some  
overly-proscriptive site taxonomization from the early days has been relaxed.  
Especially in the case of X and Telegram, arguments have been made that there is good reason for some users  
to remain active. These platforms are still toxic, so every link gets a label. This does not stigmatize  
the poster.  
Serial posters of violating content will eventually collect an account label.

### My post linking interesting news from Al Jazeera got labeled _disinfo-link_, can I appeal?

No. Al Jazeera is Gulf petrostate 60/40 disinformation. The label warns unwary readers to think twice  
before amplifying a particular report. Is this really factual, or subtly slanted to trigger a response?  
Prefer alternate sources.  
Petrostate funded 60/40 actors commingle factual content to build credibility with overt anti-democratic  
and antisemitic content. Topic is covered in more detail on moderation service public timeline.  
Other examples:  
* Visegrad24, linked to MAGA fascist Jack Posobiec, also alleged to run the fascist _EndWokeness_ X account
* Radio Genoa, run by a Cambodian ex-pat to foment anti-immigrant hate in the EU
It's a cliche, but before you repost this stuff, consider _cui bono?_ russia's weaponization of refugee flows  
from African countries where PMC Wagner operates is well-documented. The goal is to destroy the EU.

### Wow you labeled (for example) NY Times disinfo, seems extreme?

Desperate times, desperate measures. As a NY blow-in it disappoints me tremendously that it has come  
to this.  
Sane-washing MAGA fascism as though the MAGA GOP is just another political party is deliberate  
disinformation, given the resources to hand at NYT and other US MSM outlets who are doing this.   
See 60/40 disinfo dissemination above.  
These labels indicate a subjective _caveat lector_ from this service, while a _disinfo_ label on   
_russia Today_'s account is simply factual. This places the onus on readers to do their own  
filtering and not just trigger-amplify these _mixed-bag_ sources.  
Virality Is Not Success: users should go back to X if they miss the dopamine-addict hit of its  
inauthentic virality.

### What are future plans for the service?

_**Continue to refine matching rules.**_   
Simple string matching on a large dataset is pretty effective.  
Keep up with new/missed tropes and off-site producers.

_**Near-realtime moderation of toxic content per-post, and repeat offenders at the account level**_   
Disinfo and misinfo rely on virality and repetition to survive.
Existing platform moderation approaches fail (by design) according to Einstein's definition of  
insanity. Bluesky's labeling approach is different.  
Community Notes are too slow and wastes the time of a volunteer labor force with far better things to do.  
Platform moderation usually tries to serves too many competing interests and should focus on strict  
legality in target markets - remove/suspend CSAM, conform to DSA, obey authoritarian edicts with minimal  
impact on out-of-scope users, etc. Moderation by virtue signaling to any given section of the user base  
is a fool's errand. Help each community build their own moderation service to do that. Provides advanced  
tools and tips. Evangelize community labelers to flag toxic but legal content. Recognize that 'toxic' is  
subjective. Labels forewarn community members - in this case, anybody choosing to subscribe to a  
labeler - of content they are likely to want to avoid.
[The flaw in this plan is that the majority of users view moderation as a fire-and-forget mechanism  
to asynchronously delete content they don't like, and get cross when it "does not work". Education is key.  
Platform moderation team keeps you legal  
Platform Engineering team provides tooling for you to self-police toxic but legal content.]

_**Faster labeling, with the same error rate**_  
Early results were a mixed bag to say the least. Labeling errors cause frustration and loss of trust.
Current appeal and observed error rate is manageable. Keep the equilibrium, while reducing latency  
between content publication and label application.

_**Graph introspection**_  
tbh no idea how this would work or the use cases. Build it and ideas will come, maybe. Existing  
code tracks LRU caches of "frequently-active" accounts and posts. Externalize and enrich this  
skeleton on a GraphQL-compliant DB, probably neo4j.  
Do we need a graph of all activity over time? Probably not. Things got a lot more interesting in  
late 2024. Current code records latest firehose sequence number every hour, we can pick a start  
point based on that.

_**Stay transparent and impartial**_  
The service labels anti-Arab hate as well as antisemitic hate.  
On Bluesky, the latter just far outnumbers the former. If the resulting labels make you think the  
service is biased, that's on you.
We label "MAG\*t" and "libt\*rd" the same.  
[Do you see how this works? Don't play the disinfo game by using either of these hateful slurs.]  
All records are available for review on appeal or inquiry. SLA for provision: "as fast as I  
can". Vague, but authentic.