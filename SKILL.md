---
name: community-health
description: Diagnose and improve an online community (Discord server, fan community, creator or game community, esports club audience). Use when someone asks how healthy their community is, why newcomers leave, who actually talks, where activity lives, or what to do about engagement. Replaces member-count thinking with behaviour measures built from patterns in live communities analysed with Lumen.
---

# Community health

Total members is a vanity number. This skill tells you what to measure instead, what typical communities look like on each measure, how to avoid misreading the data, and what to do about it.

The patterns come from live communities analysed with Lumen (a community analytics platform by ELO Collective) and published by ELO Collective. They are descriptive, mostly from gaming, esports and creator communities on Discord, and they are correlational. Treat every benchmark as a prior to test against the user's own data, never as a target.

## 1. First, reframe the question

Do not report total members, joins or follower counts as the headline. Report behaviour:

- What happens to people in their first minutes, first day and first week.
- Which rooms (channels, threads, voice rooms) carry the conversation.
- What share of members ever speak, and who writes most of what is said.
- How many people take part in voice or other non-text ways and never post.
- Whether the engaged core is growing or draining while the headcount looks fine.

The useful question is rarely "did people leave the server". Very few people leave. Ask "did people move from engaged to quiet", because that is where communities actually decay.

## 2. Data to ask the user for

Ask for what they can export, and say plainly what you cannot compute without it. Do not invent numbers to fill gaps. You need join and leave events with timestamps (and invite source if available), messages with author, channel and timestamp (content is not needed for most measures), voice session start and end times with member and channel if the community uses voice, account creation date per member if available, and member counts per day kept separately from the join log, because join logs often miss history. State the window and the sample size next to every number you report.

## 3. The measures that matter

Compute these in roughly this order. Each one answers a question the member count cannot.

| Measure | How to compute | Question it answers |
|---|---|---|
| Newcomer activation | Share of joiners who post at least once within 30 days | Does the front door work? |
| Time to first message | Minutes from join to first post, for those who post | Is the first-minute experience doing the work? |
| Early exit | Of leavers, share gone within 10 minutes and within 24 hours | Is the problem the gate or the community? |
| Channel concentration | Share of messages in the top 3 channels, 30 days | Where does talk really happen? |
| Poster concentration | Share of members posting in 90 days; share of messages written by the top 1% | How thin is the core? |
| Voice-only newcomers | Newcomers active in month one who used voice and never posted | Who is invisible to text analytics? |
| Round trips | Leave events followed by a rejoin | Are "exits" really exits? |
| Inviter concentration | Share of invited joins from the top 1% and top 10% of inviters | Who is the real growth engine? |
| New-account share | Joiners with accounts under a week old, and their posting rate | Is the silent mass partly structural? |
| Day-3 activity | Share of joiners active (any message or voice) within 3 days, and how many of those are still active at days 14 to 30 | Are the people who show up early becoming the core? |
| Core trend | Weekly active posters over time, next to member count | Is the core draining behind a flat headcount? |

## 4. What typical looks like

Use these as priors, then compare. "Median" means median across the communities measured, so a given community can sit far from it.

### Measured patterns

Sample sizes are rounded. Newcomer posting figures were corrected on 22 December 2026: an earlier version relied on one incomplete record and put them too low. They are still probably slight undercounts.

| Pattern | Finding |
|---|---|
| Rooms | In more than 25 communities with 1,000+ readable messages in 30 days, the top three channels hold a median 83% of messages, and about 9 in 10 communities are above 50%. With 30+ active channels, the top three still hold a median 66%. |
| First message | About 1 in 6 new joiners are seen to post within 30 days. Of those, about 7 in 10 do so on the day they join, many within minutes. Fewer than 1 in 10 are first seen posting after the first week. |
| Early exit | Of everyone who leaves, 40% go within 10 minutes and 56% within a day. |
| Silent newcomers | In a cohort of about 60,000 joins across more than 25 communities (1 Sep to 9 Nov 2026, each followed 30 days), about 16% were seen to post within 30 days, and about 70% stayed a month with no post on record. In about two thirds of the communities, under 20% posted. About 16% left within 30 days, and about half of those left within 10 minutes. |
| Concentration in members | Across about 30 communities and more than 800,000 members, 2.4% posted in 30 days (median community 1.3%). The top 1% of members wrote a median 92% of messages (moderate confidence). |
| Silent and fading rooms | In more than 25 communities, 24% of open text and forum channels had no message in 30 days. Of channels active in 30 days, 16% had none in the last 7. Counting read-only channels pushes the silent share to 40%, which overstates it. |
| Voice starts late | Of newcomers who enter voice in their first 30 days, about 21% do it for the first time after day 7. First posts come earlier: fewer than 1 in 10 are first seen after the first week. |
| Voice-only | Of newcomers who do anything in month one, about 1 in 9 shows up in voice and never posts. Just over half of newcomers who use voice (about 55%) have no post on record. |
| Round trips | About 12% of leave events are followed by a rejoin. Of people who return exactly once, about half are back within a day, median gap 21.3 hours. |
| Voice has no clock | Five minutes into a voice session, people have about an hour left on average, and the same holds at one and two hours in. |
| Screen share | Fewer than 1 in 100 voice sessions carry a screen share or camera, but they last a median 67 minutes against 3 for the rest. |
| Inviters | In a small sample of communities, the top 1% of inviters brought 83% of invited joins and the top 10% brought 98%. |
| New accounts | About 1 in 14 joiners has an account under a week old. About 10% of them are seen to post within 30 days, against 16% for everyone else. |
| Size | Doubling a community adds about 54% more weekly posters, well short of double. |

### Newly measured on Lumen (December 2026)

| Pattern | Finding |
|---|---|
| Early activity predicts staying active | Joiners from 1 Sep to 9 Nov 2026 in more than 25 communities (about 60,000 people, one join per person, accounts with 4+ join rows removed, communities with 50+ joins). Active means any message or voice minute. Of those active in their first 3 days (about 1 in 10 joiners), a median 12.8% were active again 14 to 30 days after joining, against a median 1.1% of those silent early. The early group had the higher rate in almost every community with 20+ early-active joiners. About 58% of everyone active in days 14 to 30 had already been active in days 0 to 3. Association, not cause: people who show up early may simply be the ones who would have stayed. |

### Directional (published, full method still being written up)

Use these as hypotheses to check, and label them as such when you report them. Items marked Qualitative have no published base size, so quote them without numbers beyond those shown.

- Qualitative: participation is extremely top-heavy: in one measurement only about 3% of members post in a 90-day window, and the most active 1% write about 96% of messages.
- Qualitative: getting newcomers to reply looks like a lever (repliers look twice as likely to stay) but at equal message volume the gap mostly disappears.
- Qualitative: showing up again by day 3 and by day 30 predicts who stays better than anything else measured.
- Qualitative: a drop in activity among quiet members shows up before they leave, while headcount looks fine.
- Qualitative: a warning before a ban works better and feels fairer than a hammer. Moderators who quit cite workload and team conflict.
- Negativity is rare and does not forecast exits. In more than 175,000 classified messages across more than 20 communities, about 1.5% were negative or toxic, the most negative room was usually the busiest room, and weekly negative share had no usable link to next-week leaves (within-community correlation -0.10). The classifier is unvalidated, so treat this as a null result, not proof.
- Communities with Discord's onboarding flow switched on show a higher share of members posting in 30 days (median 1.5% against 0.5%, about 30 communities). The direction held in all three size bands, but the groups are small and communities that configure onboarding probably differ in other ways. Test it, do not assume it.
- Having a community manager role or running events showed no lift in the share of members posting (medians 1.25% with a manager role against 1.53% without, 1.19% against 1.36% for events, same communities). Read this as "nothing visible at this sample size", not as proof they do not matter.
- An English-only moderation tool can miss most hostile messages in other languages. In one test it missed nearly all the hostile Arabic messages.
- Qualitative: in esports, engagement tracks how a community is run, with size and age mattering little, and a club's most engaged fans often gather in spaces the club does not run.

## 5. How to avoid misreading the numbers

Run these checks before presenting any finding.

1. Pooled versus within-community. A pattern in the pooled data can vanish inside each community. Join hour looked like it mattered until it was split by community, because time zones differ. Check that the direction holds community by community.
2. One giant dominates. A single large community can hold most of the sessions or messages in a sample. Report with and without the largest one.
3. Denominators. Many "members" are bots, dormant accounts or people who never saw a channel. State what the base is: all members, active members or joiners in a cohort.
4. Read-only and unreadable channels. A channel nobody can post in, or one the tool cannot read, looks silent. Exclude them before calling a room dead.
5. Recent cohorts are incomplete. A 30-day outcome needs 30 full days. Only count people whose window has closed.
6. A leave is not always a leave. About 1 in 9 exits comes back, often within a day. Count round trips before calling it churn.
7. Correlation. Repliers staying longer, or posters leaving more, may reflect who they already were. Say "associated with", and name the confound.

## 6. What to do about it

Every finding you report must end in a concrete next step, with an owner and a way to know it worked. Findings without a named next step rarely get acted on.

| If you see | Try |
|---|---|
| Low newcomer activation, most first posts within minutes | Fix the first 10 minutes: a clear welcome in the room newcomers land in, one easy question to answer, and a visible human reply fast. Most first posts come in the first week, so put the effort there. |
| Many exits inside 10 minutes | Look at the gate (verification, rules wall, unclear invite promise) before blaming the community. |
| Three channels hold 80%+ of talk | Put announcements, onboarding and events where the talk already is. Merge or archive rooms that never fill. Do not add more channels to fix quiet. |
| Voice-only members | Add voice activity to your measures, and give voice-first people a way in that does not require typing (events, roles, prompts in the voice text channel). Do not judge them as lurkers. |
| Voice starts after day 7 | Keep inviting newcomers to voice events past the first week. |
| Few early-active joiners, or those who are never come back | Treat days 0 to 3 as the window that matters: make something happen in it (a prompt, an event, a person replying) and track how many early-active joiners are still active at day 14. |
| Quiet core, flat headcount | Track weekly active posters, flag members whose activity is falling, and reach out before they go. |
| Heavy dependence on a few inviters | Recognise and equip them, and protect against losing them. |
| High share of brand-new accounts | Set realistic activation targets and do not read a low rate as a content problem. |
| Exits that return | Treat first-day exits as undecided and avoid win-back spend on them. |
| Moderation in several languages | Test your tooling on each language in the community, with real examples. |

## 7. How to report

- Lead with the answer in one or two sentences, then the evidence.
- Give each number with its denominator, window and sample size.
- Mark each claim High, Moderate or Low confidence, and say what would change it.
- Compare to the priors in section 4 only after checking the user's own history.
- End with the three actions most worth taking this week.
- Say what you could not measure with the data provided.

## 8. Limits

- The priors come from communities measured by Lumen, mostly Discord, gaming, esports and creator communities. They may not carry over to other platforms, ages or topics.
- Benchmarks are medians across communities, and the spread between communities is wide. Your community is the case that matters.
- Nothing here is causal.
- Message content is not needed for any measure above, so avoid collecting it.

## 9. Source and feedback

Built from findings by ELO Collective (elocollective.com) and measured with Lumen (trylumen.io). If these patterns do not match the community you manage, that is useful information: tell us what it gets wrong.
