#  MapProxy Project Steering Committee Guidelines

Last updated: 2020-08-28

## Summary

This document describes how the MapProxy Project Steering Committee (PSC) determines membership, and makes decisions on all aspects of the MapProxy project - both technical and non-technical.

Examples of PSC responsibilities:

 - setting the overall development road map
 - developing technical standards and policies (e.g. coding standards, file naming conventions, etc…)
 - ensuring regular releases (major and maintenance) of MapProxy software
 - reviewing RFCs
 - project infrastructure (e.g. issue tracker, source code management, hosting options, etc…)
 - formalization of affiliation with external entities such as OSGeo
 - setting project priorities, especially with respect to project sponsorship

In brief the project team votes on proposals on the [mapproxy-dev](https://lists.osgeo.org/mailman/listinfo/mapproxy-dev) mailing list. Proposals are available for review for at least five days, and a single veto is sufficient delay progress though ultimately a majority of members can pass a proposal.

## Current List of PSC Members

- [Denis Rykov](https://github.com/drnextgis)
- [Johannes Weskamm](https://github.com/weskamm)
- [Just van den Broecke](https://github.com/justb4)
- [Matt Walker](https://github.com/walkermatt)
- [Oliver Tonnhofer](https://github.com/olt)
- [Ramūnas Dronga](https://github.com/ramunasd)
- [Tom Kralidis](https://github.com/tomkralidis)

## Detailed Process

 - Proposals are written up and submitted on the mapproxy-dev mailing list for discussion and voting, by any interested party, not just committee members.
 - Proposals need to be available for review for at least five business days before a final decision can be made.
 - Respondents may vote using the following rubric:
   - "+1": support for the proposal and a willingness to support implementation.
   - "+0" indicate mild support, but has no effect.
   - "0" to indicate no opinion.
   - "-0" to indicate mild disagreement, but has no effect. 
   - "-1" to veto a proposal, but must provide clear reasoning and alternate approaches to resolving the problem within the five days.
 - Anyone may comment on proposals on the list, but only members of the Project Steering Committee’s votes will be counted.
 - A proposal will be accepted if it receives +2 (including the author) and no vetoes (-1).
 - If a proposal is vetoed, and it cannot be revised to satisfy all parties, then it can be resubmitted for an override vote in which a majority of all eligible voters indicating +1 is sufficient to pass it. Note that this is a majority of all committee members, not just those who actively vote.
 - Upon completion of discussion and voting the author should announce whether they are proceeding (proposal accepted) or are withdrawing their proposal (vetoed).
 - The Chair gets a vote.
 - The Chair is responsible for keeping track of who is a member of the Project Steering Committee (perhaps as part of a PSC file in GIT).
 - Addition and removal of members from the committee, as well as selection of a Chair should be handled as a proposal to the committee.
 - The Chair adjudicates in cases of disputes about voting.

## When is a Vote Required?

 - Any change to committee membership (new members, removing inactive members)
 - Changes to project infrastructure (e.g. tool, location or substantive configuration)
 - Anything that could cause backward compatibility issues
 - Adding substantial amounts of new code
 - Changing inter-subsystem APIs, or objects
 - Issues of procedure
 - When releases should take place
 - Anything dealing with relationships with external entities such as OSGeo
 - Anything that might be controversial

## Committee Membership

The PSC is made up of individuals consisting of technical contributors (e.g. developers) and prominent members of the MapProxy user community. There is no set number of members for the PSC although the initial desire is to set the membership between 5-10 members.

### Adding Members

Any member of the mapproxy or mapproxy-dev mailing list may nominate someone for committee membership at any time. Only existing PSC committee members may vote on new members. Nominees must receive a majority vote from existing members to be added to the PSC.

### Stepping Down

If for any reason a PSC member is not able to fully participate then they certainly are free to step down. If a member is not active (e.g. no voting, no IRC or email participation) for a period of 12 months then the committee reserves the right to seek nominations to fill that position. Should that person become active again (hey, it happens) then they would certainly be welcome, but would require a nomination.

## Membership Responsibilities

### Guiding Development

Members should take an active role guiding the development of new features they feel passionate about. Once a change request has been accepted and given a green light to proceed does not mean the members are free of their obligation. PSC members voting “+1” for a change request are expected to stay engaged and ensure the change is implemented and documented in a way that is most beneficial to users. Note that this applies not only to change requests that affect code, but also those that affect the web site, technical infrastructure, policies and standards.

### Participation

PSC members are expected to be active on the mapproxy-dev mailing lists, subject to Open Source mailing list etiquette. Non-developer members of the PSC are not expected to respond to coding level questions, however they are expected to provide their thoughts and opinions on user level requirements and compatibility issues when RFC discussions take place.
