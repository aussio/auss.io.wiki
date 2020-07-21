# SQL vs NoSQL

...

# CAP Theorum

CAP stands for Consistency, Availability, Partition-tolerant. The CAP Theorum states that these are the main things that you care about when using a database, but that **you can only have two of these all of the time**.

**Consistency:** When I read something, I want that to be the most recent thing that I've written.
**Availability:** When I try to write or try to read, I want that action to work.
**Partition-tolerant:** When you have a cluster of database nodes, some of the nodes should be able to go away and then come back online and the database should continue working.

Example:
You and a buddy are working on a story for work within Google Docs from your own computers. When you write something, it shows up on his screen. When he writes something, it shows up on your screen. Suddenly, your internet goes out. You now have a "network partition" and you and your buddy are no longer able to see each other's updates or communicate those updates. You're in the zone though, so you decide to continue working on the story and Google Doc saves your changes locally.

Your boss then calls you up and asks how the story is going. You now have a choice - Availability or Consistency. If you are to ensure you are consistent with your writing partner's version of the story, you will need to tell your boss that you are unable to update her at this time. You could otherwise choose to give her _some_ answer and tell her your version of the story even though you know that it's probably some amount different than your writing partner's story, assuming he also continued working on it.

That is the fundamental trade off according to the CAP theorum.