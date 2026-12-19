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
  <svg viewBox="0 0 675 205" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 1: System diagram comparing the wordbase workflow (living branch, doc, read request, wordbase) in parallel with the codebase workflow (local branch, diff or commit, pull request, codebase).">
    <defs>
      <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#111111" />
      </marker>
    </defs>

    <!-- Row labels -->
    <text x="6" y="54" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#444444">wordbase</text>
    <text x="6" y="160" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#444444">codebase</text>

    <!-- Vertical dashed parallel lines -->
    <line x1="158" y1="70" x2="158" y2="136" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />
    <line x1="303" y1="70" x2="303" y2="136" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />
    <line x1="446" y1="70" x2="446" y2="136" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />
    <line x1="599" y1="70" x2="599" y2="136" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" />

    <!-- Middle parallel labels (with background mask over dashed line) -->
    <rect x="118" y="94" width="80" height="16" fill="#ffe6ef" />
    <text x="158" y="106" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">draft / jam</text>

    <rect x="268" y="94" width="70" height="16" fill="#ffe6ef" />
    <text x="303" y="106" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">check in</text>

    <rect x="396" y="94" width="100" height="16" fill="#ffe6ef" />
    <text x="446" y="106" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">assigned review</text>

    <rect x="559" y="94" width="80" height="16" fill="#ffe6ef" />
    <text x="599" y="106" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" fill="#555555">shared repo</text>

    <!-- Top row: WordBase -->
    <rect x="95" y="30" width="126" height="40" fill="#ffe6ef" stroke="#111111" stroke-width="1.2" />
    <text x="158" y="54" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#000000"><tspan font-weight="bold">living</tspan> branch</text>
    <line x1="221" y1="50" x2="253" y2="50" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow)" />

    <rect x="255" y="30" width="96" height="40" fill="#ffe6ef" stroke="#111111" stroke-width="1.2" />
    <text x="303" y="54" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#000000">doc</text>
    <line x1="351" y1="50" x2="383" y2="50" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow)" />

    <rect x="385" y="30" width="122" height="40" fill="#ffe6ef" stroke="#111111" stroke-width="1.2" />
    <text x="446" y="54" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#000000">read request</text>
    <line x1="507" y1="50" x2="539" y2="50" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow)" />

    <rect x="541" y="30" width="116" height="40" fill="#ffe6ef" stroke="#111111" stroke-width="1.5" />
    <text x="599" y="54" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" font-weight="bold" fill="#000000">wordbase</text>

    <!-- Bottom row: CodeBase -->
    <rect x="95" y="136" width="126" height="40" fill="#ffe6ef" stroke="#444444" stroke-width="1.1" />
    <text x="158" y="160" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#222222">local branch</text>
    <line x1="221" y1="156" x2="253" y2="156" stroke="#444444" stroke-width="1.1" marker-end="url(#arrow)" />

    <rect x="255" y="136" width="96" height="40" fill="#ffe6ef" stroke="#444444" stroke-width="1.1" />
    <text x="303" y="160" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#222222">diff / commit</text>
    <line x1="351" y1="156" x2="383" y2="156" stroke="#444444" stroke-width="1.1" marker-end="url(#arrow)" />

    <rect x="385" y="136" width="122" height="40" fill="#ffe6ef" stroke="#444444" stroke-width="1.1" />
    <text x="446" y="160" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" fill="#222222">pull request</text>
    <line x1="507" y1="156" x2="539" y2="156" stroke="#444444" stroke-width="1.1" marker-end="url(#arrow)" />

    <rect x="541" y="136" width="116" height="40" fill="#ffe6ef" stroke="#444444" stroke-width="1.3" />
    <text x="599" y="160" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12.5" font-weight="bold" fill="#222222">codebase</text>
  </svg>
  <figcaption><b>Figure 1:</b> Parallel workflow between a living wordbase and a codebase.</figcaption>
</figure>

By **living** branch, I mean documents that people come back to and think together in. I do research in tech policy and law, and my absolute favorite part of doing research is when my co-authors and I are jamming on the keyboard together in real time—mutually suggesting edits and adding thoughts onto a document as we go.

The final paper comes out of a process where we situate our thoughts in light of each other's. Valuing this process—which often looks like a lot of bullet points, suggested edits, and semi-complete sentences—over polish helps maintain executional honesty.

## checking in the doc

When a team (or an individual) jamming on the living branch decides a feature is ready to be "checked in" to the wordbase, the written feature would need sign-off on execution responsibility. This includes:

- When the feature will be ready and in what form.
- How (inevitable) changes during technical execution will be reflected back in the doc (or in a different doc).
- Who owns which part of the execution.

Someone working on a different feature—or a feature that the proposed change could touch—would be responsible for reviewing the document. That reviewer has a slightly greater incentive to respond to it because:

- It came from the authors' jam, and the authoring team is expected to actually execute on it.
- The words in a read request are isolated changes to the design, situated in the context of their own features.
- Other reviewers are reciprocating on their own read requests.

Just like pull requests, these "read requests" would be tracked and assigned in tooling.

## making room to think big

Of course, there is a time and place for documents meant for thinking through blue-sky ideas that may not be executed yet, or shouldn't be forced onto a strict timeline. In software engineering, research repos and production codebases are often split for the same reason. Those documents can live in a separate set of repositories.

## i am but a cog in the machine

Finally, this is no holier-than-thou moment. I have definitely sent my fair share of one-shot AI-generated design docs. But it's only because they were sent to me first. ;)
