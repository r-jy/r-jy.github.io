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
  <svg viewBox="0 0 675 224" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 1: System diagram comparing the wordbase workflow (a wild leafy living branch, a folded-corner document read request, and a wordbase cloud) in parallel with the codebase workflow (a git local branch, a code diff pull request, and a codebase cloud).">
    <defs>
      <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#111111" />
      </marker>
    </defs>

    <!-- Row labels -->
    <text x="6" y="48" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#444444">wordbase</text>
    <text x="6" y="176" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#444444">codebase</text>

    <!-- Vertical dashed parallel lines -->
    <line x1="175" y1="92" x2="175" y2="140" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />
    <line x1="383" y1="92" x2="383" y2="140" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />
    <line x1="588" y1="92" x2="588" y2="140" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />

    <!-- Middle parallel labels -->
    <rect x="130" y="106" width="90" height="16" fill="#ffe6ef" />
    <text x="175" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">draft / iterate</text>

    <rect x="333" y="106" width="100" height="16" fill="#ffe6ef" />
    <text x="383" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">assigned review</text>

    <rect x="551" y="106" width="74" height="16" fill="#ffe6ef" />
    <text x="588" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">check in</text>

    <!-- TOP ROW: WORDBASE -->
    <!-- Wild leafy living branch icon centered around (175, 36) -->
    <g stroke="#111111" stroke-width="1.3" fill="none" stroke-linecap="round" stroke-linejoin="round">
      <!-- trunk & wild boughs -->
      <path d="M 175 56 C 175 44, 174 36, 172 22" />
      <path d="M 174 44 C 164 40, 156 32, 148 24" />
      <path d="M 174 38 C 184 34, 194 28, 202 20" />
      <path d="M 162 36 C 160 28, 162 20, 164 14" />
      <path d="M 186 32 C 192 26, 194 18, 192 12" />
      <path d="M 175 49 C 184 48, 193 45, 200 40" />
      <!-- little leaves -->
      <path d="M 148 24 C 142 22, 141 16, 147 16 C 151 16, 151 21, 148 24 Z" fill="#ffe6ef" />
      <path d="M 164 14 C 159 10, 162 5, 167 8 C 170 10, 168 14, 164 14 Z" fill="#ffe6ef" />
      <path d="M 172 22 C 168 16, 174 11, 177 16 C 179 19, 175 22, 172 22 Z" fill="#ffe6ef" />
      <path d="M 192 12 C 190 6, 197 6, 198 11 C 198 14, 194 14, 192 12 Z" fill="#ffe6ef" />
      <path d="M 202 20 C 206 15, 212 18, 208 23 C 206 25, 203 23, 202 20 Z" fill="#ffe6ef" />
      <path d="M 200 40 C 205 37, 209 41, 205 44 C 202 45, 200 43, 200 40 Z" fill="#ffe6ef" />
    </g>
    <text x="175" y="72" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#000000"><tspan font-weight="bold">living</tspan> branch</text>
    <text x="175" y="86" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(team jam / many edits)</text>

    <line x1="238" y1="42" x2="328" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow)" />

    <!-- Folded-corner document icon for read request centered around (383, 35) -->
    <g stroke="#111111" stroke-width="1.3" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 365 14 L 391 14 L 401 24 L 401 56 L 365 56 Z" />
      <path d="M 391 14 L 391 24 L 401 24" fill="none" />
      <line x1="371" y1="28" x2="388" y2="28" stroke-width="1.1" />
      <line x1="371" y1="35" x2="395" y2="35" stroke-width="1.1" />
      <line x1="371" y1="42" x2="395" y2="42" stroke-width="1.1" />
      <line x1="371" y1="49" x2="386" y2="49" stroke-width="1.1" />
    </g>
    <text x="383" y="72" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#000000">read request</text>
    <text x="383" y="86" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(isolated doc change)</text>

    <line x1="436" y1="42" x2="538" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow)" />

    <!-- Stacked folders with papers peeking out for wordbase centered around (588, 38) -->
    <g stroke="#111111" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round" stroke-linecap="round">
      <!-- back folder -->
      <path d="M 556 24 L 568 24 L 572 28 L 598 28 L 598 48 L 556 48 Z" />
      <!-- paper sticking out of back folder -->
      <rect x="564" y="16" width="24" height="16" />
      <line x1="568" y1="21" x2="583" y2="21" stroke-width="0.9" />
      <!-- front folder back -->
      <path d="M 566 28 L 580 28 L 584 32 L 616 32 L 616 56 L 566 56 Z" />
      <!-- papers peeking out of front folder -->
      <rect x="572" y="18" width="22" height="18" transform="rotate(-5 583 27)" />
      <line x1="576" y1="23" x2="589" y2="22" stroke-width="0.9" />
      <line x1="577" y1="27" x2="590" y2="26" stroke-width="0.9" />
      <rect x="588" y="17" width="22" height="19" transform="rotate(4 599 26)" />
      <line x1="592" y1="22" x2="606" y2="23" stroke-width="0.9" />
      <line x1="592" y1="26" x2="604" y2="27" stroke-width="0.9" />
      <!-- front folder pocket -->
      <path d="M 564 34 L 618 34 L 615 56 L 567 56 Z" />
    </g>
    <text x="588" y="72" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" font-weight="bold" fill="#000000">wordbase</text>

    <!-- BOTTOM ROW: CODEBASE -->
    <!-- Git branch icon for local branch centered around (175, 166) -->
    <g stroke="#444444" stroke-width="1.3" fill="#ffe6ef" stroke-linecap="round">
      <line x1="146" y1="176" x2="204" y2="176" />
      <path d="M 158 176 C 166 176, 168 158, 178 158 L 200 158" fill="none" />
      <circle cx="152" cy="176" r="3.2" />
      <circle cx="179" cy="158" r="3.2" />
      <circle cx="196" cy="158" r="3.2" />
      <circle cx="196" cy="176" r="3.2" />
    </g>
    <text x="175" y="198" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#222222">local branch</text>
    <text x="175" y="212" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(many commits)</text>

    <line x1="238" y1="168" x2="328" y2="168" stroke="#444444" stroke-width="1.1" marker-end="url(#arrow)" />

    <!-- Code diff page icon for pull request centered around (383, 166) -->
    <g stroke="#444444" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 365 145 L 391 145 L 401 155 L 401 186 L 365 186 Z" />
      <path d="M 391 145 L 391 155 L 401 155" fill="none" />
      <!-- + line -->
      <line x1="371" y1="160" x2="375" y2="160" stroke-width="1.1" />
      <line x1="373" y1="158" x2="373" y2="162" stroke-width="1.1" />
      <line x1="379" y1="160" x2="394" y2="160" stroke-width="1.1" />
      <!-- - line -->
      <line x1="371" y1="168" x2="375" y2="168" stroke-width="1.1" />
      <line x1="379" y1="168" x2="391" y2="168" stroke-width="1.1" />
      <!-- + line -->
      <line x1="371" y1="176" x2="375" y2="176" stroke-width="1.1" />
      <line x1="373" y1="174" x2="373" y2="178" stroke-width="1.1" />
      <line x1="379" y1="176" x2="395" y2="176" stroke-width="1.1" />
    </g>
    <text x="383" y="198" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#222222">pull request</text>
    <text x="383" y="212" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(isolated code diff)</text>

    <line x1="436" y1="168" x2="546" y2="168" stroke="#444444" stroke-width="1.1" marker-end="url(#arrow)" />

    <!-- Repository cylinder icon for codebase centered around (588, 166) -->
    <g stroke="#444444" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 560 152 L 560 179 C 560 184 616 184 616 179 L 616 152" />
      <ellipse cx="588" cy="152" rx="28" ry="7.5" />
    </g>
    <text x="588" y="173" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="11" fill="#333333">&lt;/&gt;</text>
    <text x="588" y="198" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" font-weight="bold" fill="#222222">codebase</text>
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

    <!-- Stacked folders with papers peeking out for wordbase -->
    <g stroke="#111111" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round" stroke-linecap="round">
      <path d="M 524 66 L 536 66 L 540 70 L 566 70 L 566 90 L 524 90 Z" />
      <rect x="532" y="58" width="24" height="16" />
      <line x1="536" y1="63" x2="551" y2="63" stroke-width="0.9" />
      <path d="M 534 70 L 548 70 L 552 74 L 584 74 L 584 98 L 534 98 Z" />
      <rect x="540" y="60" width="22" height="18" transform="rotate(-5 551 69)" />
      <line x1="544" y1="65" x2="557" y2="64" stroke-width="0.9" />
      <line x1="545" y1="69" x2="558" y2="68" stroke-width="0.9" />
      <rect x="556" y="59" width="22" height="19" transform="rotate(4 567 68)" />
      <line x1="560" y1="64" x2="574" y2="65" stroke-width="0.9" />
      <line x1="560" y1="68" x2="572" y2="69" stroke-width="0.9" />
      <path d="M 532 76 L 586 76 L 583 98 L 535 98 Z" />
    </g>
    <text x="556" y="120" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#000000">wordbase</text>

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

Of course, there is a time and place for documents meant for thinking through blue-sky ideas that may not be executed yet, or shouldn't be forced onto a strict timeline. These ideas can belong in an isolated wordbase. In software engineering, research repos and production codebases are often split for the same reason.

## i am but a cog in the machine

Finally, this is no holier-than-thou moment. I have definitely sent my fair share of one-shot AI-generated design docs. But it's only because they were sent to me first. ;)
