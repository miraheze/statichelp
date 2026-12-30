---
title: Tech:Noticeboard
---

`{{ {{/header}} }}`

<!-- DO NOT MODIFY THIS AUTOARCHIVE VALUE UNLESS YOU KNOW WHAT YOU ARE DOING -->

```
{{ {{Autoarchive/config
|archive = Tech:Noticeboard/Archive %(counter)d
|algo = old(31d)
|counter = 1
|maxarchivesize = 150K
|archiveheader = {{Archive}} |minthreadstoarchive = 1
}} }}
```
 `{{ {{Navigation Miraheze}} }}`

## Maps has been globally disabled 

Hello,

Following credible reports of a security vulnerability in the [Maps extension](https://meta.miraheze.org/wiki/mw:Extension:Maps), we have decided to disable the extension on all wikis until the security of it can be ensured. There are no signs of the vulnerability being used on Miraheze and we remain uncompromised.

We will be notifying you again once the extension is re-enabled. We apologize for the inconvenience and are happy to answer any questions regarding the matter.

[Skye (Miraheze)](https://meta.miraheze.org/wiki/User:Skye_(Miraheze)) ([talk](https://meta.miraheze.org/wiki/User_talk:Skye_(Miraheze)))<br />
MediaWiki Specialist<br />
02:33, 27 May 2026 (UTC)

   Cargo extension’s default map feature is unfortunately not very user-friendly for our use case.
   We previously relied on the Maps extension to use Leaflet-based interactive maps together with Cargo queries.
   Is there any recommended alternative for interactive mapping after the removal of Maps? [Kijo Sora](https://meta.miraheze.org/wiki/User:Kijo_Sora) ([talk](https://meta.miraheze.org/wiki/User_talk:Kijo_Sora)) 05:06, 27 May 2026 (UTC)
   I think this might be (related to) [issue #898 on ProfessionalWiki/Maps@Github](https://meta.miraheze.org/wiki/github:ProfessionalWiki/Maps/issues/898) (Maps 12.1.2 vs. SMW 7.0.0); correct me otherwise. --[Routhwick](https://meta.miraheze.org/wiki/User:Routhwick) ([talk](https://meta.miraheze.org/wiki/User_talk:Routhwick)) 08:21, 27 May 2026 (UTC)
      [On the other hand](https://meta.miraheze.org/wiki/github:ProfessionalWiki/Maps/security/advisories/GHSA-4h7g-5542-v3fc)... --[Routhwick](https://meta.miraheze.org/wiki/User:Routhwick) ([talk](https://meta.miraheze.org/wiki/User_talk:Routhwick)) 08:12, 29 May 2026 (UTC)
         CVSS 8.6. Yes, the extension has to remain offline until that's fixed. --[Robkelk](https://meta.miraheze.org/wiki/User:Robkelk) ([talk](https://meta.miraheze.org/wiki/User_talk:Robkelk)) 12:54, 29 May 2026 (UTC)
   Furthermore, it wasn't functioning fully anymore. [Wazzimagiygg](https://meta.miraheze.org/wiki/User:Wazzimagiygg) ([talk](https://meta.miraheze.org/wiki/User_talk:Wazzimagiygg)) 18:45, 27 May 2026 (UTC)
      If you're talking about the issue where some map tiles don't load, perhaps [phab:T15102](https://meta.miraheze.org/wiki/phab:T15102) might address the matter. --[Robkelk](https://meta.miraheze.org/wiki/User:Robkelk) ([talk](https://meta.miraheze.org/wiki/User_talk:Robkelk)) 18:58, 27 May 2026 (UTC)
   I'd like to kindly ask if there's any news yet regarding this extension? Without maps (GeoJSON), my wiki isn't very useful, and almost every wiki page displays a map in an infobox. [Weltbibliographie](https://meta.miraheze.org/wiki/User:Weltbibliographie) ([talk](https://meta.miraheze.org/wiki/User_talk:Weltbibliographie)) 18:11, 31 July 2026 (UTC)
      Another vulnerability was found: [https://github.com/ProfessionalWiki/Maps/security/advisories/GHSA-rg4f-xvhj-mw22](https://github.com/ProfessionalWiki/Maps/security/advisories/GHSA-rg4f-xvhj-mw22)
      Considering this was found using Claude Code, the same tool that the maintainer uses, we have serious doubts that the maintainer has even considered security at all. [TheWWRNerdGuy](https://meta.miraheze.org/wiki/User:TheWWRNerdGuy) ([talk](https://meta.miraheze.org/wiki/User_talk:TheWWRNerdGuy)) 18:14, 31 July 2026 (UTC)

Hoping you can sort out the issue, maps are an important element for my wikis. [Bertie](https://meta.miraheze.org/wiki/User:Bertie) ([talk](https://meta.miraheze.org/wiki/User_talk:Bertie)) 06:18, 27 May 2026 (UTC)

I'm having trouble finding a CVE for this vulnerability (although I admit it's been nearly a decade since I was involved in IT security, so maybe I'm looking in the wrong place). What's the CVSS score for this vuln, and has the extension's maintainers provided a timeline on mitigation and resolution of the issue? In the meantime, what's available as a replacement? --[Robkelk](https://meta.miraheze.org/wiki/User:Robkelk) ([talk](https://meta.miraheze.org/wiki/User_talk:Robkelk)) 12:01, 27 May 2026 (UTC)

   Not all vulnerabilities end up getting a CVE, and even then it wouldn't be public yet. Unfortunately there is no direct drop-in replacement but you may have some success with [Kartographer](https://meta.miraheze.org/wiki/mw:Extension:Kartographer). We've also determined the need to perform a review of the extension for more issues. We don't have an exact timeline for this, but we aim to minimize its inavailability due to high usage and lack of replacement. [Skye](https://meta.miraheze.org/wiki/User:Skye) ([talk](https://meta.miraheze.org/wiki/User_talk:Skye)) 21:01, 27 May 2026 (UTC)
      Kartographer has its own share of bugs, as documented this month at [phab:T15384](https://meta.miraheze.org/wiki/phab:T15384). --[Routhwick](https://meta.miraheze.org/wiki/User:Routhwick) ([talk](https://meta.miraheze.org/wiki/User_talk:Routhwick)) 21:17, 27 May 2026 (UTC)
         Yeah, that makes sense. [DarkMatterMan4500](https://meta.miraheze.org/wiki/User:DarkMatterMan4500) ([talk](https://meta.miraheze.org/wiki/User_talk:DarkMatterMan4500)) ([contribs](https://meta.miraheze.org/wiki/Special:Contributions/DarkMatterMan4500)) 16:49, 21 June 2026 (UTC)

It's been a month and a half since the last update on this. Could we get a status update, please, even if it's "no change since the end of July"? -- [Robkelk](https://meta.miraheze.org/wiki/User:Robkelk) ([talk](https://meta.miraheze.org/wiki/User_talk:Robkelk)) 00:25, 20 September 2026 (UTC)

   After nearly half a year without maps in my map-based wiki, so I’d like to ask again if there’s any news and whether the extension might be available again soon. Now that it’s winter, I’d like to work on my wiki full steam ahead and get it online in a few months, but unfortunately that’s not possible with broken links instead of maps showing regional outlines. Thanks for any updates! [Weltbibliographie](https://meta.miraheze.org/wiki/User:Weltbibliographie) ([talk](https://meta.miraheze.org/wiki/User_talk:Weltbibliographie)) 10:32, 14 November 2026 (UTC)
      There are no updates [RhinosF1 (Miraheze)](https://meta.miraheze.org/wiki/User:RhinosF1_(Miraheze)) ([talk](https://meta.miraheze.org/wiki/User_talk:RhinosF1_(Miraheze))) 10:38, 14 November 2026 (UTC)
      the closest thing to an update is [phorge:T15794#330174](https://meta.miraheze.org/wiki/phorge:T15794#330174). [Jenny on Wiki](https://meta.miraheze.org/wiki/User:Jenny_on_Wiki) ([talk](https://meta.miraheze.org/wiki/User_talk:Jenny_on_Wiki)) 12:12, 15 November 2026 (UTC)
         After reading T15794 and then reading T15738 which was linked from that ticket, The comment "If we ever re-enable the extension" made by PetraMagna in T15738 in early August makes me worry. Are we *ever* going to get Maps back? If we're not going to get Maps back, please provide the migration strategy to a replacement extension. -- [Robkelk](https://meta.miraheze.org/wiki/User:Robkelk) ([talk](https://meta.miraheze.org/wiki/User_talk:Robkelk)) 14:10, 15 November 2026 (UTC)
            [Robkelk](https://meta.miraheze.org/wiki/User:Robkelk), does [Kartographer](https://meta.miraheze.org/wiki/mw:Extension:Kartographer) provide at least *some* comparable and potentially useful functionality for you? [Doug](https://meta.miraheze.org/wiki/User:Doug) ([talk](https://meta.miraheze.org/wiki/User_talk:Doug)) 18:19, 22 December 2026 (UTC)
               I don't know. Do we have access to a tile server? Is there a migration path from Maps to Kartographer? (I've asked both of these questions in since-closed threads in the past an never received a reply.) -- [Robkelk](https://meta.miraheze.org/wiki/User:Robkelk) ([talk](https://meta.miraheze.org/wiki/User_talk:Robkelk)) 20:05, 22 December 2026 (UTC)
                `{{ {{ping|Doug}} }}`, how much work have you done on this since I replied to your question? -- [Robkelk](https://meta.miraheze.org/wiki/User:Robkelk) ([talk](https://meta.miraheze.org/wiki/User_talk:Robkelk)) 15:52, 27 December 2026 (UTC)
                     We do have it set to OpenStreetMap as a tile server although there's been some reports of it not working in the last few weeks. I have asked one of our engineers who is around over this festive period to take a look as a priority. Doug has done no work on this as he is not part of the tech team. I apologise for the length of time this has been unavailable, there has been an ever growing number of security incidents for us to deal with but we shouldn't have failed to help you for so long. [RhinosF1 (Miraheze)](https://meta.miraheze.org/wiki/User:RhinosF1_(Miraheze)) ([talk](https://meta.miraheze.org/wiki/User_talk:RhinosF1_(Miraheze))) 16:57, 28 December 2026 (UTC)
                   `{{ {{ping|Robkelk}} }}` Yes, we have a tile server: Kartographer is configured to use OpenStreetMap ([https://tile.openstreetmap.org](https://tile.openstreetmap.org)), and interactive maps work. The recent failures were caused by:
                     * "Kartographer Static Mapframe" being enabled (static previews use a Wikimedia-only /img/ endpoint, which returns 400 on OSM);
                     * templates passing mapstyle="osm-intl" or "osm" (also Wikimedia-only styles; omit mapstyle to use the default);
                     * private wikis not sending a Referer to OSM, which OSM blocks. This has been fixed globally.
                     Migration from Maps is manual: enable Kartographer and JsonConfig in ManageWiki, keep Static Mapframe disabled, and rewrite ``/`<map>` usage to Kartographer's `<mapframe>`/`<maplink>`. Kartographer is not a drop-in replacement for every Maps feature (e.g. Cargo map queries), but it covers basic interactive maps and markers.
                     See [mw:Extension:Kartographer](https://meta.miraheze.org/wiki/mw:Extension:Kartographer). If you tell me which wiki/templates you're migrating, I can take a look. [Waki285 (Miraheze)](https://meta.miraheze.org/wiki/User:Waki285_(Miraheze)) ([talk](https://meta.miraheze.org/wiki/User_talk:Waki285_(Miraheze))) 17:41, 28 December 2026 (UTC)
                        From what I'm reading, you're saying that you would prefer to not fix Maps. I would prefer to not have to do a manual migration, since the supermajority of our maps are coded onto the single pages that use them (48 individual pages and 8 templates on kanrikyara). `{{ {{ping|Labster}} }}`, is your offer that you made on the kanrikyara wiki to do the necessary security review of Maps still on the table? -- [Robkelk](https://meta.miraheze.org/wiki/User:Robkelk) ([talk](https://meta.miraheze.org/wiki/User_talk:Robkelk)) 15:48, 29 December 2026 (UTC)
                           The issue is not that we would rather not fix Maps, we are not the developers of it and we can't control what third parties do with code they control. We have to manage the risk to the tens of thousands of wikis we host. [RhinosF1 (Miraheze)](https://meta.miraheze.org/wiki/User:RhinosF1_(Miraheze)) ([talk](https://meta.miraheze.org/wiki/User_talk:RhinosF1_(Miraheze))) 20:56, 29 December 2026 (UTC)

## New Request for feedback on changes to default MediaWiki settings 

A discussion is on-going about several proposed changes to Miraheze's default MediaWiki settings at [Tech:Noticeboard/Request for feedback: changes to default MediaWiki settings (2)](/tech-docs/technoticeboard-request_for_feedback_changes_to_default_mediawiki_settings_(2)). Please cast your vote or express your thoughts about these changes. [PetraMagna](https://meta.miraheze.org/wiki/User:PetraMagna) ([talk](https://meta.miraheze.org/wiki/User_talk:PetraMagna)) 02:04, 18 October 2026 (UTC)

## Recent breaking change to ManageWiki extension 

It looks like the [ManageWiki](https://meta.miraheze.org/wiki/mw:Extension:ManageWiki) extension underwent some significant upgrades. While laudable, it seems the changes caused some unnecessary breaking effects, deleting non-standard user groups. On [<code>librarymakerswiki</code>](https://meta.miraheze.org/wiki/mh:librarymakers), I [created](https://meta.miraheze.org/wiki/mh:librarymakers:Special:Redirect/logid/1787) a `gatekeeper` user group, which now no longer exists. In another case, on [<code>hypotheticalweatherwiki</code>](https://meta.miraheze.org/wiki/mh:hypotheticalweather), [Drew Indigo (nee Hypercane)](https://meta.miraheze.org/wiki/User:Drew_Indigo) had to re-add `rollbacker` to me despite never removing it. I believe these are related and wanted to send a note that this change had breaking effects, so you can highlight this for the Technology Team in terms of potential training gaps (i.e., missed script run, etc.). [Doug](https://meta.miraheze.org/wiki/User:Doug) ([talk](https://meta.miraheze.org/wiki/User_talk:Doug)) 19:46, 22 November 2026 (UTC)
   [Reception123](https://meta.miraheze.org/wiki/User:Reception123) and [Universal Omega](https://meta.miraheze.org/wiki/User:Universal_Omega), did either of you miss this message? Should I file a task on [Phorge](https://meta.miraheze.org/wiki/Phorge) instead (if this is potentially fixable)? [Doug](https://meta.miraheze.org/wiki/User:Doug) ([talk](https://meta.miraheze.org/wiki/User_talk:Doug)) 18:18, 22 December 2026 (UTC)
      There was already a task on Phorge. A script went wrong that deleted all groups with only one right. We have fixed the bug that caused it so it never happens again but there is no way for us to restore them so the groups will have to be recreated manually unfortunately. [Universal Omega](https://meta.miraheze.org/wiki/User:Universal_Omega) ([talk](https://meta.miraheze.org/wiki/User_talk:Universal_Omega)) 18:29, 22 December 2026 (UTC)
          Ah, thanks for the prompt reply! Glad you guys diagnosed the issue and were able to correct the script. Do you mind linking the Phorge task here, so I can review it? [Doug](https://meta.miraheze.org/wiki/User:Doug) ([talk](https://meta.miraheze.org/wiki/User_talk:Doug)) 19:59, 22 December 2026 (UTC)
            [T16058](https://meta.miraheze.org/wiki/phorge:T16058) [Universal Omega](https://meta.miraheze.org/wiki/User:Universal_Omega) ([talk](https://meta.miraheze.org/wiki/User_talk:Universal_Omega)) 20:03, 22 December 2026 (UTC)
                Thanks! Edit conflict. lol [Doug](https://meta.miraheze.org/wiki/User:Doug) ([talk](https://meta.miraheze.org/wiki/User_talk:Doug)) 20:04, 22 December 2026 (UTC)
             Nevermind. Found it, I think! [Phorge](https://meta.miraheze.org/wiki/Phorge) [#T16058](https://meta.miraheze.org/wiki/phorge:T16058). Thanks, [Google overview](https://share.google/aimode/cTYu0m9uDoOhz67rp). [Doug](https://meta.miraheze.org/wiki/User:Doug) ([talk](https://meta.miraheze.org/wiki/User_talk:Doug)) 20:03, 22 December 2026 (UTC)

## MediaWiki 1.47 upgrade in progress 

The Technology Team is currently in the process of upgrading to MediaWiki 1.47. If you encounter any issues, please report them on [Phorge](https://meta.miraheze.org/wiki/Phorge). You can see some of the changes in MediaWiki 1.47 on the [MediaWiki/1.47](https://meta.miraheze.org/wiki/MediaWiki/1.47) page.

Currently, all new wikis, as well as all inactive and closed wikis, have been upgraded. We are now in the process of upgrading all remaining (active) wikis. [PetraMagna (Miraheze)](https://meta.miraheze.org/wiki/User:PetraMagna_(Miraheze)) ([talk](https://meta.miraheze.org/wiki/User_talk:PetraMagna_(Miraheze))) 21:17, 10 December 2026 (UTC)

## Request for feedback: Limited self-deletion of wikis 

In a [recently closed advisory RfC](https://meta.miraheze.org/wiki/Requests_for_Comment/Reducing_Superfluous_Steward_Supervision#Proposal_2.1:_Wiki_deletion_by_a_bureaucrat), a proposal to allow for limited self deletion was defeated by an 8-6 vote. The main issue identified was that it allowed wiki deletions even where there are multiple bureaucrats or editors are therefore it was considered that there were risks of abuse. I'd like to propose a much narrower alternative that would cover the vast majority of cases that currently must be dealt with by Stewards and that wouldn't present any risks of abuse, since it would only apply where no other users have ever edited the wiki. If there are any objections or comments regarding this new proposal, feel free to add them below.

**A bureaucrat has the ability to delete a wiki if they are the sole bureaucrat and the sole editor of that wiki. Bureaucrat deletions must be logged on Meta Miraheze.**

[Reception123](https://meta.miraheze.org/wiki/User:Reception123) [(talk)](https://meta.miraheze.org/wiki/User_talk:Reception123) ([<span style="color:#33FFE3; font-weight: bold;">C</span>](https://meta.miraheze.org/wiki/Special:Contributions/Reception123)) 08:06, 14 December 2026 (UTC)
    My "oppose" !vote was more procedural in the sense that there was a lack of criteria for deletion. How about this? Allow for self-deletion of any wikis construed as either "personal wikis" or "organizational wikis" in accordance with [Wiki governance policy](https://meta.miraheze.org/wiki/Wiki_governance_policy). Would that work, [Reception123](https://meta.miraheze.org/wiki/User:Reception123)? The reason why I have problems with your proposal is that there are many common sense cases, such as organizational wikis and personal wikis, where there is more than one "bureaucrat," and by doing so, this may inadvertently promote bureaucrats from removing the 'bureaucrat' bit from other bureaucrats so they can self-delete a wiki. My proposed definition would also be in keeping with the existing [global policy](https://meta.miraheze.org/wiki/:Category:Global_policies), since those type of wikis aren't governed according to traditional community-centric norms. Additionally, in so doing, it would codify the *purpose* of the 'purpose' field in [Special:RequestWiki](https://meta.miraheze.org/wiki/Special:RequestWiki). [Doug](https://meta.miraheze.org/wiki/User:Doug) ([talk](https://meta.miraheze.org/wiki/User_talk:Doug)) 18:16, 22 December 2026 (UTC)

----
**[Go to Source &rarr;](https://meta.miraheze.org/wiki/Tech:Noticeboard)**