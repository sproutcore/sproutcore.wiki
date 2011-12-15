# RFC 1 : Project Governance

Author: unicoletti

Created: 12/15/2011

Implemented: 12/15/2011

Status: open

Voting history: -

## Description

This RFC describes the governance rules for the projects under the Sproutcore github account. It may be changed by following the rules outlined in this RFC.

## Scope

The rules established by this RFC must be applied in the following cases:

1. Any change to project membership (e.g. new committers, reviewers, stepping down)
2. Changes to project infrastructure (e.g. tool, location or hosting)
3. Anything that could cause backward compatibility issues
4. Adding substantial amounts of new code
5. Changing inter-subsystem APIs, or objects
6. Issues of procedure
7. Anything dealing with relationships with external entities (e.g. Apple, Ember.js)
8. Anything that might be controversial

## Rules

Whenever a condition arises that is comprised under the scope established in the previous section the Project Owners will ensure that the following process is followed:

1. redaction of a new RFC under the project wiki by the proposing/interested party. Only a Committer, Reviewer, Owner or Administrator can submit new RFCs. RFCs written by other parties must be endorsed by one of these roles. Endorsement implies responsibility and must be stated in the RFC heading
2. opening of a discussion thread on the Sproutcore developers user group. The discussion should stay open for at least one working week to allow for sufficient review
3. after the discussion has ended or one working week the RFC can be put up for voting or can be closed if it did not gather enough support
4. the voting should occur on the Sproutcore developers user group by starting a new thread. Each committer, reviewer and owner gets a vote. Contributors, users or any other entity do not get a vote. +1 indicates support, 0,+0,-0 indicate no opinion, mild support, mild disagreement, -1 indicates a veto. -1 votes must be justified in the spirit of true collaboration
5. if the RFC has at least 2 votes and no vetoes it is considered adopted and the proposing party can take whatever action the RFC prescribes. If the RFC does not get 2 votes or is vetoed it is not approved and its status is withdrawn
6. the status of an adopted RFC becomes implemented when work has been completed
7. a withdrawn RFC can be put up for a new discussion and voting session an unlimited number of times, provided that at least one month has passed between each session. The RFC should also be amended so that is is not identical in meaning to the version previously withdrawn

After an RFC has been subject to discussion and voting the outcome of these two phases must be recorded by the proposer in the RFC itself.

## RFC writing guidelines

RFCs must be added as wiki pages to the relevant project. They must have:

* a title which clearly states the RFC subject
* a heading indicating creation date, implementation date, author(s), endorsement, status and voting history
* a brief introduction
* a detailed description (can be break up in different sections according to RFC complexity)
* a recording of each discussion and voting history

## Bootstrapping

This RFC must be bootstrapped by initially receiving endorsement by at least one committer, reviewer, owner or administrator.

## Outcome

If approved this RFC prescribes that it be mandatorily applied to any item stated in the _Scope_ paragraph.
