
# Business Rules

## Easy Checks

BR-1 There are no overlaps between acts at a gig, i.e. no two performances in the same gig may occur simultaneously.

BR-4 Acts can perform at multiple disjoint times for the same gig. For example, an act may perform a first half, followed by an interval, then a second half. However, acts only receive one fee per gig regardless of how many times they perform (e.g. if an act’s actgigfee is 1000 and they perform twice in a gig they still only receive £1000).

BR-7 The first performance of a gig must start at the gig’s gigdatetime

BR-9 Gigs must be at least 60 minutes long (i.e., the final act of a gig must finish at least 60 minutes after the start of the gig).

## Rules requiring complex checks



BR-2 Any period during which no act is performing is an interval (break) and must be between 15 and 30 minutes (inclusive). There does not need to be an interval between performances by diOerent acts (e.g., it is valid for act 1 to start at 19:30, with a duration of 60 minutes, then act 2 to start at 20:30).

BR-3 Acts cannot be in two venues at the same time, and require at least a 60-minute gap to allow them time to travel between diYerent venues. An act can travel from gig A to gig B before the end of gig A so long as they have finished performing at gig A. You do not need to consider whether an act would travel from gig A to gig B and then back to gig A. Cancelled gigs should be ignored when applying this rule.

BR-5 Each performance is between 15 minutes and 90 minutes long (inclusive). The same act cannot perform twice in a row without a break – either an interval (see BR-2) or another act.

BR-6 At a given venue, there must be at least 180 minutes between the end of one gig and the start of the next gig (to give the venue time to clean/setup). Cancelled gigs should be ignored when applying this rule.

BR-8 A gig must not sell more tickets than its venue’s capacity (i.e. for each gig, there should not be more tickets sold than the capacity of the venue).


BR-10 Gigs must start between 9:00am and 11:59pm and finish no later than 1am; gigs involving 'Rock' or 'Pop' must finish by 11:00pm (inclusive) to prevent disruption to neighbouring residents. Genres are case sensitive, and “involving” means at any point during the gig.

