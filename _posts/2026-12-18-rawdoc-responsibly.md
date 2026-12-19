---
layout: post
title: "rawdoc responsibly: the case for a living wordbase"
date: 2026-12-18
summary: "Design doc graveyards, read requests, and borrowing the social contract of codebases for team writing."
---

It's no secret that, along with an explosion in the amount of code generated, there is also an explosion in the number of engineering design docs.

Worse, many teams deal with a graveyard of design docs that are hard to track and were never executed on. People think they've come up with new ideas and projects for the team (and are excited by them!), only to find they were already articulated in a design doc lying dormant in a graveyard somewhere.

This dampens team spirit all around.

## the missing social contract

Design doc graveyards happen when there isn't a social contract that:

- Design docs are actually reviewed—meaning someone is responsible for reviewing them and valued for doing so.
- Authors execute on what's in their design doc, with clear ownership over portions of the articulated design.

Without that shared norm, instead of reviewing or building on top of an existing doc, new docs are generated that reference the original—multiplying the graveyard rather than moving a shared plan forward.

Here's one proposal for lifting spirits: living documents that comprise a "wordbase."

## from living branch to wordbase

In a codebase, a pull request must be reviewed—typically by an assigned reviewer—before entering the codebase. And there are plenty of tools that track and assign changes, like ticket tracking in Atlassian or ServiceNow.

Similarly, a wordbase would comprise words, documents, or folders of documents, updated through read requests. Just like pull requests, read requests would also be valued for:

- **Isolation**: how cleanly scoped the proposed changes are.
- **Context**: how well they are situated within the broader system of projects.

Whereas code changes start on a local branch, the documents that get "checked in" to a wordbase should come from a **living** branch built for team collaboration.

<figure class="post-figure">
  <svg viewBox="0 0 675 210" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 1: System diagram comparing the wordbase workflow (living branch, read request, wordbase) in parallel with the codebase workflow (local branch, pull request, codebase).">
    <defs>
      <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#111111" />
      </marker>
    </defs>

    <!-- Row labels -->
    <text x="6" y="57" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#444444">wordbase</text>
    <text x="6" y="167" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#444444">codebase</text>

    <!-- Vertical dashed parallel lines -->
    <line x1="175" y1="76" x2="175" y2="138" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />
    <line x1="383" y1="76" x2="383" y2="138" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />
    <line x1="585" y1="76" x2="585" y2="138" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />

    <!-- Middle parallel labels -->
    <rect x="130" y="98" width="90" height="16" fill="#ffe6ef" />
    <text x="175" y="110" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">draft / iterate</text>

    <rect x="333" y="98" width="100" height="16" fill="#ffe6ef" />
    <text x="383" y="110" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">assigned review</text>

    <rect x="548" y="98" width="74" height="16" fill="#ffe6ef" />
    <text x="585" y="110" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">check in</text>

    <!-- Top row: WordBase -->
    <rect x="95" y="28" width="160" height="48" fill="#ffe6ef" stroke="#111111" stroke-width="1.2" />
    <text x="175" y="49" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#000000"><tspan font-weight="bold">living</tspan> branch</text>
    <text x="175" y="65" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(team jam / many edits)</text>
    <line x1="255" y1="52" x2="300" y2="52" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow)" />

    <rect x="303" y="28" width="160" height="48" fill="#ffe6ef" stroke="#111111" stroke-width="1.2" />
    <text x="383" y="49" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#000000">read request</text>
    <text x="383" y="65" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(isolated doc change)</text>
    <line x1="463" y1="52" x2="518" y2="52" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow)" />

    <path d="M 544 76 L 626 76 C 643 76 654 67 654 55 C 654 44 645 36 633 35 C 629 22 616 15 600 17 C 590 10 573 11 564 21 C 549 20 536 29 536 42 C 525 45 520 53 522 63 C 524 71 533 76 544 76 Z" fill="#ffe6ef" stroke="#111111" stroke-width="1.4" stroke-linejoin="round" />
    <text x="588" y="56" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" font-weight="bold" fill="#000000">wordbase</text>

    <!-- Bottom row: CodeBase -->
    <rect x="95" y="138" width="160" height="48" fill="#ffe6ef" stroke="#444444" stroke-width="1.1" />
    <text x="175" y="159" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#222222">local branch</text>
    <text x="175" y="175" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(many commits)</text>
    <line x1="255" y1="162" x2="300" y2="162" stroke="#444444" stroke-width="1.1" marker-end="url(#arrow)" />

    <rect x="303" y="138" width="160" height="48" fill="#ffe6ef" stroke="#444444" stroke-width="1.1" />
    <text x="383" y="159" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#222222">pull request</text>
    <text x="383" y="175" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(isolated code diff)</text>
    <line x1="463" y1="162" x2="518" y2="162" stroke="#444444" stroke-width="1.1" marker-end="url(#arrow)" />

    <path d="M 544 186 L 626 186 C 643 186 654 177 654 165 C 654 154 645 146 633 145 C 629 132 616 125 600 127 C 590 120 573 121 564 131 C 549 130 536 139 536 152 C 525 155 520 163 522 173 C 524 181 533 186 544 186 Z" fill="#ffe6ef" stroke="#444444" stroke-width="1.3" stroke-linejoin="round" />
    <text x="588" y="166" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" font-weight="bold" fill="#222222">codebase</text>
  </svg>
  <figcaption><b>Figure 1:</b> Parallel workflow between a living wordbase and a codebase.</figcaption>
</figure>

By **living** branch, I mean a shared set of rough draft documents that people come back to and think together in.

I do research in tech policy and law, and my absolute favorite part of doing research is when my co-authors and I are jamming on the keyboard together in real time—mutually suggesting edits and adding thoughts onto a document as we go.

The final paper comes out of a process where we situate our thoughts in light of each other's. Valuing this process—which often looks like a lot of bullet points, suggested edits, and semi-complete sentences—over polish helps maintain executional honesty. Similarly, the doc that eventually gets "checked in" might comprise a lot of "commits" by various team members.

## checking in the doc

When a team (or an individual) jamming on the living branch decides a feature is ready to be "checked in" to the wordbase, the written feature would need sign-off on execution responsibility. This includes:

- When the feature will be ready and in what form.
- How (inevitable) changes during technical execution will be reflected.
- Who owns which part of the execution.

<figure class="post-figure">
  <svg viewBox="0 0 640 172" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 2: Stick-figure diagram showing an authoring team exchanging a tracked read request and feedback with an assigned reviewer on an adjacent feature, followed by an explicit sign-off arrow accepting the doc into the wordbase.">
    <defs>
      <marker id="arrow2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#111111" />
      </marker>
      <!-- Simple plain stick figure centered at (0,0) -->
      <g id="stick-person">
        <circle cx="0" cy="-20" r="6.5" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
        <line x1="0" y1="-13.5" x2="0" y2="5" stroke="#111111" stroke-width="1.3" stroke-linecap="round" />
        <line x1="-10" y1="-5" x2="10" y2="-5" stroke="#111111" stroke-width="1.3" stroke-linecap="round" />
        <line x1="0" y1="5" x2="-8" y2="20" stroke="#111111" stroke-width="1.3" stroke-linecap="round" />
        <line x1="0" y1="5" x2="8" y2="20" stroke="#111111" stroke-width="1.3" stroke-linecap="round" />
      </g>
    </defs>

    <!-- Authoring team (two stick figures) -->
    <use href="#stick-person" transform="translate(56, 76)" />
    <use href="#stick-person" transform="translate(88, 76)" />
    <text x="72" y="120" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#000000">authoring team</text>
    <text x="72" y="135" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(living branch)</text>

    <!-- Short back-and-forth arrows -->
    <text x="206" y="42" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" font-weight="bold" fill="#000000">read request</text>
    <text x="206" y="56" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">isolated change + plan</text>
    <line x1="126" y1="66" x2="284" y2="66" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow2)" />

    <line x1="286" y1="98" x2="128" y2="98" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow2)" />
    <text x="206" y="116" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" font-weight="bold" fill="#000000">feedback</text>
    <text x="206" y="130" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">context + reciprocity</text>

    <!-- Assigned reviewer (stick figure) -->
    <use href="#stick-person" transform="translate(340, 76)" />
    <text x="340" y="120" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#000000">assigned reviewer</text>
    <text x="340" y="135" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(adjacent feature)</text>

    <!-- Clear exit / acceptance arrow to wordbase -->
    <text x="444" y="72" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" font-weight="bold" fill="#000000">✓ sign-off</text>
    <line x1="388" y1="82" x2="500" y2="82" stroke="#111111" stroke-width="1.3" marker-end="url(#arrow2)" />
    <text x="444" y="98" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">accepted</text>

    <!-- Wordbase cloud -->
    <path d="M 526 102 L 594 102 C 609 102 618 93 618 82 C 618 72 610 64 599 63 C 596 51 584 44 570 46 C 562 39 547 40 540 49 C 527 48 516 57 516 69 C 507 72 503 80 505 89 C 507 97 515 102 526 102 Z" fill="#ffe6ef" stroke="#111111" stroke-width="1.4" stroke-linejoin="round" />
    <text x="561" y="83" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" font-weight="bold" fill="#000000">wordbase</text>

    <!-- Subtle footer note inside diagram -->
    <text x="206" y="158" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#666666">tracked &amp; assigned in tooling</text>
  </svg>
  <figcaption><b>Figure 2:</b> The read-request loop between an authoring team and an assigned reviewer.</figcaption>
</figure>

Someone working on a different feature—or a feature that the proposed change could touch—would be responsible for reviewing the document. That reviewer has a slightly greater incentive to respond to it because:

- It came from the authors' jam, and the authoring team is expected to actually execute on it.
- The words in a read request are isolated changes to the design, situated in the context of their own features.
- Other reviewers are reciprocating on their own read requests.

Just like pull requests, these "read requests" would be tracked and assigned in tooling.

## making room to think big

Of course, there is a time and place for documents meant for thinking through blue-sky ideas that may not be executed yet, or shouldn't be forced onto a strict timeline. In software engineering, research repos and production codebases are often split for the same reason.

## i am but a cog in the machine

Finally, this is no holier-than-thou moment. I have definitely sent my fair share of one-shot AI-generated design docs. But it's only because they were sent to me first. ;)
