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

Without that shared norm, instead of reviewing or building on top of an existing doc, new docs are generated—multiplying the graveyard rather than moving a shared plan forward.

Here's one proposal for lifting spirits: living documents that comprise a "wordbase."

## from living branch to wordbase

In a codebase, a pull request is valued for how isolated the changes are, how well they are situated within the broader system, and how well they reuse existing infrastructure. It must also be reviewed—typically by an assigned reviewer—before entering the codebase. And there are plenty of tools that track and assign changes, like ticket tracking in Atlassian or ServiceNow.

Similarly, a wordbase would comprise words, documents, or folders of documents, updated through read requests—with, you guessed it, an assigned reviewer. Assigned doc reviewers are already in place in plenty of teams, of course, but here the review acts as a real barrier to entry into the wordbase. Just like code in pull requests, docs in read requests would also be valued for:

- **Isolation**: how cleanly scoped the proposed changes are.
- **Context**: how well they are situated within the broader system of projects—and how well they build on existing work rather than reinventing it.

Whereas code changes start on a local branch, the documents that get "checked in" to a wordbase should come from a **living** branch built for team collaboration.

<figure class="post-figure">
  <svg viewBox="0 0 560 222" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 1: System diagram comparing the wordbase workflow (a wild leafy living branch, a folded-corner document read request, and stacked wordbase folders) in parallel with the codebase workflow (a git local branch, a code diff pull request, and a codebase repository).">
    <defs>
      <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#111111" />
      </marker>
    </defs>

    <!-- Row labels -->
    <text x="4" y="48" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#444444">wordbase</text>
    <text x="4" y="176" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#444444">codebase</text>

    <!-- Vertical dashed parallel lines -->
    <line x1="145" y1="92" x2="145" y2="140" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />
    <line x1="312" y1="92" x2="312" y2="140" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />
    <line x1="482" y1="92" x2="482" y2="140" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />

    <!-- Middle parallel labels -->
    <rect x="102" y="106" width="86" height="16" fill="#ffe6ef" />
    <text x="145" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">draft / iterate</text>

    <rect x="264" y="106" width="96" height="16" fill="#ffe6ef" />
    <text x="312" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">assigned review</text>

    <rect x="448" y="106" width="68" height="16" fill="#ffe6ef" />
    <text x="482" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">check in</text>

    <!-- TOP ROW: WORDBASE -->
    <!-- Wild leafy living branch icon centered around (145, 36) -->
    <g stroke="#111111" stroke-width="1.3" fill="none" stroke-linecap="round" stroke-linejoin="round">
      <path d="M 145 56 C 145 44, 144 36, 142 22" />
      <path d="M 144 44 C 134 40, 126 32, 118 24" />
      <path d="M 144 38 C 154 34, 164 28, 172 20" />
      <path d="M 132 36 C 130 28, 132 20, 134 14" />
      <path d="M 156 32 C 162 26, 164 18, 162 12" />
      <path d="M 145 49 C 154 48, 163 45, 170 40" />
      <path d="M 118 24 C 112 22, 111 16, 117 16 C 121 16, 121 21, 118 24 Z" fill="#ffe6ef" />
      <path d="M 134 14 C 129 10, 132 5, 137 8 C 140 10, 138 14, 134 14 Z" fill="#ffe6ef" />
      <path d="M 142 22 C 138 16, 144 11, 147 16 C 149 19, 145 22, 142 22 Z" fill="#ffe6ef" />
      <path d="M 162 12 C 160 6, 167 6, 168 11 C 168 14, 164 14, 162 12 Z" fill="#ffe6ef" />
      <path d="M 172 20 C 176 15, 182 18, 178 23 C 176 25, 173 23, 172 20 Z" fill="#ffe6ef" />
      <path d="M 170 40 C 175 37, 179 41, 175 44 C 172 45, 170 43, 170 40 Z" fill="#ffe6ef" />
    </g>
    <text x="145" y="72" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#000000"><tspan font-weight="bold">living</tspan> branch</text>
    <text x="145" y="86" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(team jam / many edits)</text>

    <line x1="204" y1="42" x2="266" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow)" />

    <!-- Folded-corner document icon for read request centered around (312, 35) -->
    <g stroke="#111111" stroke-width="1.3" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 294 14 L 320 14 L 330 24 L 330 56 L 294 56 Z" />
      <path d="M 320 14 L 320 24 L 330 24" fill="none" />
      <line x1="300" y1="28" x2="317" y2="28" stroke-width="1.1" />
      <line x1="300" y1="35" x2="324" y2="35" stroke-width="1.1" />
      <line x1="300" y1="42" x2="324" y2="42" stroke-width="1.1" />
      <line x1="300" y1="49" x2="315" y2="49" stroke-width="1.1" />
    </g>
    <text x="312" y="72" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#000000">read request</text>
    <text x="312" y="86" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(isolated feature add via doc)</text>

    <line x1="364" y1="42" x2="428" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow)" />

    <!-- Stacked folders with papers peeking out for wordbase centered around (482, 38) -->
    <g stroke="#111111" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round" stroke-linecap="round">
      <path d="M 450 24 L 462 24 L 466 28 L 492 28 L 492 48 L 450 48 Z" />
      <rect x="458" y="16" width="24" height="16" />
      <line x1="462" y1="21" x2="477" y2="21" stroke-width="0.9" />
      <path d="M 460 28 L 474 28 L 478 32 L 510 32 L 510 56 L 460 56 Z" />
      <rect x="466" y="18" width="22" height="18" transform="rotate(-5 477 27)" />
      <line x1="470" y1="23" x2="483" y2="22" stroke-width="0.9" />
      <line x1="471" y1="27" x2="484" y2="26" stroke-width="0.9" />
      <rect x="482" y="17" width="22" height="19" transform="rotate(4 493 26)" />
      <line x1="486" y1="22" x2="500" y2="23" stroke-width="0.9" />
      <line x1="486" y1="26" x2="498" y2="27" stroke-width="0.9" />
      <path d="M 458 34 L 512 34 L 509 56 L 461 56 Z" />
    </g>
    <text x="482" y="72" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" font-weight="bold" fill="#000000">wordbase</text>

    <!-- BOTTOM ROW: CODEBASE -->
    <!-- Git branch icon for local branch centered around (145, 166) -->
    <g stroke="#444444" stroke-width="1.3" fill="#ffe6ef" stroke-linecap="round">
      <line x1="116" y1="176" x2="174" y2="176" />
      <path d="M 128 176 C 136 176, 138 158, 148 158 L 170 158" fill="none" />
      <circle cx="122" cy="176" r="3.2" />
      <circle cx="149" cy="158" r="3.2" />
      <circle cx="166" cy="158" r="3.2" />
      <circle cx="166" cy="176" r="3.2" />
    </g>
    <text x="145" y="198" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#222222">local branch</text>
    <text x="145" y="212" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(many commits)</text>

    <line x1="204" y1="168" x2="266" y2="168" stroke="#444444" stroke-width="1.1" marker-end="url(#arrow)" />

    <!-- Code diff page icon for pull request centered around (312, 166) -->
    <g stroke="#444444" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 294 145 L 320 145 L 330 155 L 330 186 L 294 186 Z" />
      <path d="M 320 145 L 320 155 L 330 155" fill="none" />
      <line x1="300" y1="160" x2="304" y2="160" stroke-width="1.1" />
      <line x1="302" y1="158" x2="302" y2="162" stroke-width="1.1" />
      <line x1="308" y1="160" x2="323" y2="160" stroke-width="1.1" />
      <line x1="300" y1="168" x2="304" y2="168" stroke-width="1.1" />
      <line x1="308" y1="168" x2="320" y2="168" stroke-width="1.1" />
      <line x1="300" y1="176" x2="304" y2="176" stroke-width="1.1" />
      <line x1="302" y1="174" x2="302" y2="178" stroke-width="1.1" />
      <line x1="308" y1="176" x2="324" y2="176" stroke-width="1.1" />
    </g>
    <text x="312" y="198" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#222222">pull request</text>
    <text x="312" y="212" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" fill="#555555">(isolated code diff)</text>

    <line x1="364" y1="168" x2="438" y2="168" stroke="#444444" stroke-width="1.1" marker-end="url(#arrow)" />

    <!-- Repository cylinder icon for codebase centered around (482, 166) -->
    <g stroke="#444444" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 454 152 L 454 179 C 454 184 510 184 510 179 L 510 152" />
      <ellipse cx="482" cy="152" rx="28" ry="7.5" />
    </g>
    <text x="482" y="173" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="11" fill="#333333">&lt;/&gt;</text>
    <text x="482" y="198" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" font-weight="bold" fill="#222222">codebase</text>
  </svg>
  <figcaption><b>Figure 1:</b> Parallel workflow between a living wordbase and a codebase.</figcaption>
</figure>

By **living** branch, I mean a shared set of rough draft documents that people think together, or **jam**, in. The doc that eventually gets "checked in" might comprise a lot of "commits" by various team members, a result of joyful jamming.

I do research in tech policy and law, and my absolute favorite part of doing research is when my co-authors and I are jamming on the keyboard together in real time—mutually suggesting edits and adding thoughts onto a document as we go. The final paper comes out of a process where we situate our thoughts in light of each other's. Valuing this process—which often looks like a lot of bullet points, suggested edits, and semi-complete sentences—over polish helps maintain executional honesty.

## checking in the doc

When a team (or an individual) jamming on the living branch decides their doc is ready to be "checked in" to the wordbase, there are a few items on the checklist before a read request can be submitted:

<ul class="checklist">
  <li>Who owns which part of the execution.</li>
  <li>When the feature(s) will be ready and in what form.
    <ul class="checklist">
      <li>If things change, how that will be represented.</li>
    </ul>
  </li>
</ul><!-- /checklist -->

Once a doc is checked into the wordbase, there should be enough information to generate and assign tickets for the features it specifies.

<figure class="post-figure">
  <svg viewBox="0 0 560 168" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 2: Stick-figure diagram showing an authoring team exchanging a tracked read request and feedback with an assigned reviewer on an adjacent feature, followed by an explicit sign-off arrow accepting the doc into the wordbase.">
    <defs>
      <marker id="arrow2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#111111" />
      </marker>
      <g id="stick-person">
        <circle cx="0" cy="-20" r="6.5" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
        <line x1="0" y1="-13.5" x2="0" y2="5" stroke="#111111" stroke-width="1.3" stroke-linecap="round" />
        <line x1="-10" y1="-5" x2="10" y2="-5" stroke="#111111" stroke-width="1.3" stroke-linecap="round" />
        <line x1="0" y1="5" x2="-8" y2="20" stroke="#111111" stroke-width="1.3" stroke-linecap="round" />
        <line x1="0" y1="5" x2="8" y2="20" stroke="#111111" stroke-width="1.3" stroke-linecap="round" />
      </g>
    </defs>

    <g transform="translate(15, 0)">
    <!-- Authoring team (two stick figures) -->
    <use href="#stick-person" transform="translate(46, 74)" />
    <use href="#stick-person" transform="translate(76, 74)" />
    <text x="61" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" font-weight="bold" fill="#000000">authoring team</text>
    <text x="61" y="132" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">(living branch)</text>

    <!-- Short back-and-forth arrows -->
    <text x="172" y="42" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">read request</text>
    <text x="172" y="55" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">isolated change + plan</text>
    <line x1="126" y1="65" x2="218" y2="65" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow2)" />

    <line x1="220" y1="95" x2="128" y2="95" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow2)" />
    <text x="172" y="112" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">feedback</text>
    <text x="172" y="125" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">context + reciprocity</text>

    <!-- Assigned reviewer (stick figure) -->
    <use href="#stick-person" transform="translate(278, 74)" />
    <text x="278" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" font-weight="bold" fill="#000000">assigned reviewer</text>
    <text x="278" y="132" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">(adjacent feature)</text>

    <!-- Short clear exit arrow to wordbase -->
    <text x="366" y="70" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">✓ sign-off</text>
    <line x1="332" y1="80" x2="400" y2="80" stroke="#111111" stroke-width="1.3" marker-end="url(#arrow2)" />
    <text x="366" y="95" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">accepted</text>

    <!-- Stacked folders with papers peeking out for wordbase -->
    <g stroke="#111111" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round" stroke-linecap="round">
      <path d="M 424 64 L 436 64 L 440 68 L 466 68 L 466 88 L 424 88 Z" />
      <rect x="432" y="56" width="24" height="16" />
      <line x1="436" y1="61" x2="451" y2="61" stroke-width="0.9" />
      <path d="M 434 68 L 448 68 L 452 72 L 484 72 L 484 96 L 434 96 Z" />
      <rect x="440" y="58" width="22" height="18" transform="rotate(-5 451 67)" />
      <line x1="444" y1="63" x2="457" y2="62" stroke-width="0.9" />
      <line x1="445" y1="67" x2="458" y2="66" stroke-width="0.9" />
      <rect x="456" y="57" width="22" height="19" transform="rotate(4 467 66)" />
      <line x1="460" y1="62" x2="474" y2="63" stroke-width="0.9" />
      <line x1="460" y1="66" x2="472" y2="67" stroke-width="0.9" />
      <path d="M 432 74 L 486 74 L 483 96 L 435 96 Z" />
    </g>
    <text x="456" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" font-weight="bold" fill="#000000">wordbase</text>

    <!-- Subtle footer note inside diagram -->
    <text x="172" y="152" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#666666">tracked &amp; assigned in tooling</text>
    </g>
  </svg>
  <figcaption><b>Figure 2:</b> The read-request loop between an authoring team and an assigned reviewer.</figcaption>
</figure>

Someone working on a different feature—or a feature that the proposed change could touch—would be responsible for reviewing the document. That reviewer has some incentive to respond to it because:

- The authoring team is expected to actually execute on it.
- The words in a read request are isolated changes to the design, situated in the context of their own features.
- Other reviewers are reciprocating on their own read requests.

Just like pull requests, these read requests would be tracked and assigned in tooling, with responding considered a key part of how team contributions are recognized.

## making room to think big

Of course, there is a time and place for documents meant for thinking through blue-sky ideas that may not be executed yet, or shouldn't be forced onto a strict timeline. These ideas can belong in an isolated wordbase. In software engineering, research repos and production codebases are often split for the same reason.

## rawdoccing responsibly

Finally, this is no holier-than-thou moment. I have sent my fair share of one-shot AI-generated design docs. It is simply much easier these days to generate a new doc than to read or review a colleague's. And when we spend all day talking to AI—something that speaks directly to us—it's easy to lose the capacity to listen to others.

Opening to others and their proposals requires changing the social infrastructure around how we write. One way to do that? Supporting living wordbases and rawdoccing responsibly.

<figure class="post-figure">
  <svg viewBox="0 0 560 252" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 3: The full living wordbase ecosystem—an isolated wordbase for blue-sky ideas sits alongside the main flow from living branch to read request (with checklist and assigned review) to wordbase, which generates tickets into the codebase and receives execution updates back.">
    <defs>
      <marker id="arrow3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#111111" />
      </marker>
      <marker id="arrow3-muted" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#666666" />
      </marker>
    </defs>

    <!-- ROW 1: living branch -> read request -> wordbase -->
    <!-- Wild leafy living branch centered at (86, 38) -->
    <g stroke="#111111" stroke-width="1.3" fill="none" stroke-linecap="round" stroke-linejoin="round">
      <path d="M 86 58 C 86 46, 85 38, 83 24" />
      <path d="M 85 46 C 75 42, 67 34, 59 26" />
      <path d="M 85 40 C 95 36, 105 30, 113 22" />
      <path d="M 73 38 C 71 30, 73 22, 75 16" />
      <path d="M 97 34 C 103 28, 105 20, 103 14" />
      <path d="M 86 51 C 95 50, 104 47, 111 42" />
      <path d="M 59 26 C 53 24, 52 18, 58 18 C 62 18, 62 23, 59 26 Z" fill="#ffe6ef" />
      <path d="M 75 16 C 70 12, 73 7, 78 10 C 81 12, 79 16, 75 16 Z" fill="#ffe6ef" />
      <path d="M 83 24 C 79 18, 85 13, 88 18 C 90 21, 86 24, 83 24 Z" fill="#ffe6ef" />
      <path d="M 103 14 C 101 8, 108 8, 109 13 C 109 16, 105 16, 103 14 Z" fill="#ffe6ef" />
      <path d="M 113 22 C 117 17, 123 20, 119 25 C 117 27, 114 25, 113 22 Z" fill="#ffe6ef" />
      <path d="M 111 42 C 116 39, 120 43, 116 46 C 113 47, 111 45, 111 42 Z" fill="#ffe6ef" />
    </g>
    <text x="86" y="74" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12" fill="#000000"><tspan font-weight="bold">living</tspan> branch</text>
    <text x="86" y="88" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">(team jam)</text>

    <!-- Arrow 1 -> 2 -->
    <text x="178" y="34" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">checklist</text>
    <line x1="142" y1="42" x2="216" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow3)" />

    <!-- Read request doc icon centered at (262, 37) -->
    <g stroke="#111111" stroke-width="1.3" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 244 16 L 270 16 L 280 26 L 280 58 L 244 58 Z" />
      <path d="M 270 16 L 270 26 L 280 26" fill="none" />
      <line x1="250" y1="30" x2="267" y2="30" stroke-width="1.1" />
      <line x1="250" y1="37" x2="274" y2="37" stroke-width="1.1" />
      <line x1="250" y1="44" x2="274" y2="44" stroke-width="1.1" />
      <line x1="250" y1="51" x2="265" y2="51" stroke-width="1.1" />
    </g>
    <text x="262" y="74" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12" fill="#000000">read request</text>
    <text x="262" y="88" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">(assigned review)</text>

    <!-- Arrow 2 -> 3 -->
    <text x="350" y="34" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">✓ sign-off</text>
    <line x1="306" y1="42" x2="394" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow3)" />

    <!-- Wordbase stacked folders centered at (448, 40) -->
    <g stroke="#111111" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round" stroke-linecap="round">
      <path d="M 416 26 L 428 26 L 432 30 L 458 30 L 458 50 L 416 50 Z" />
      <rect x="424" y="18" width="24" height="16" />
      <line x1="428" y1="23" x2="443" y2="23" stroke-width="0.9" />
      <path d="M 426 30 L 440 30 L 444 34 L 476 34 L 476 58 L 426 58 Z" />
      <rect x="432" y="20" width="22" height="18" transform="rotate(-5 443 29)" />
      <line x1="436" y1="25" x2="449" y2="24" stroke-width="0.9" />
      <line x1="437" y1="29" x2="450" y2="28" stroke-width="0.9" />
      <rect x="448" y="19" width="22" height="19" transform="rotate(4 459 28)" />
      <line x1="452" y1="24" x2="466" y2="25" stroke-width="0.9" />
      <line x1="452" y1="28" x2="464" y2="29" stroke-width="0.9" />
      <path d="M 424 36 L 478 36 L 475 58 L 427 58 Z" />
    </g>
    <text x="448" y="74" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#000000">wordbase</text>

    <!-- VERTICAL CONNECTOR: wordbase <-> codebase -->
    <!-- Down arrow: tickets -->
    <line x1="434" y1="84" x2="434" y2="162" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow3)" />
    <text x="424" y="122" text-anchor="end" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#000000">tickets</text>
    <text x="424" y="135" text-anchor="end" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">(owned &amp; tracked)</text>

    <!-- Up dashed arrow: execution updates -->
    <line x1="464" y1="164" x2="464" y2="86" stroke="#666666" stroke-width="1.1" stroke-dasharray="3,3" marker-end="url(#arrow3-muted)" />
    <text x="474" y="122" text-anchor="start" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">updates</text>
    <text x="474" y="135" text-anchor="start" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#666666">(if plans shift)</text>

    <!-- ROW 2 RIGHT: codebase cylinder centered at (448, 192) -->
    <g stroke="#444444" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 420 178 L 420 205 C 420 210 476 210 476 205 L 476 178" />
      <ellipse cx="448" cy="178" rx="28" ry="7.5" />
    </g>
    <text x="448" y="199" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="11" fill="#333333">&lt;/&gt;</text>
    <text x="448" y="226" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#222222">codebase</text>

    <!-- ROW 2 LEFT: isolated wordbase (blue-sky ideas) -->
    <rect x="20" y="152" width="160" height="86" fill="none" stroke="#888888" stroke-width="1" stroke-dasharray="4,3" />
    <g stroke="#555555" stroke-width="1.1" fill="#ffe6ef" stroke-linejoin="round" stroke-linecap="round">
      <path d="M 78 172 L 90 172 L 94 176 L 122 176 L 122 198 L 78 198 Z" />
      <rect x="88" y="164" width="22" height="14" transform="rotate(-4 99 171)" />
      <path d="M 76 178 L 124 178 L 121 198 L 79 198 Z" />
    </g>
    <text x="100" y="214" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" fill="#333333">isolated wordbase</text>
    <text x="100" y="228" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#666666">(blue-sky ideas)</text>

    <!-- Subtle dashed arrow from isolated wordbase up to living branch -->
    <line x1="86" y1="152" x2="86" y2="96" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" marker-end="url(#arrow3-muted)" />
    <text x="94" y="128" text-anchor="start" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#666666">when ready</text>
  </svg>
  <figcaption><b>Figure 3:</b> The full living wordbase ecosystem—connecting team jamming, reviewed read requests, tickets, and code, while leaving space for blue-sky ideas in an isolated wordbase.</figcaption>
</figure>
