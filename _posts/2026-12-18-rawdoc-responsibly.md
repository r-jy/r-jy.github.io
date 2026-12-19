---
layout: post
title: "rawdoc responsibly: the case for a living wordbase"
date: 2026-12-18
summary: "Design doc graveyards, read requests, and borrowing the social contract of codebases for team writing."
---

It's no secret that, along with an explosion in the amount of code generated, there is also an explosion in the number of engineering design docs.

Worse, many teams deal with a graveyard of design docs that are hard to track and were never executed on. People think they've come up with new ideas and projects for the team (and are excited by them!), only to find they were already articulated in a design doc lying dormant in a graveyard somewhere.

This dampens team spirit all around.

<figure class="post-figure">
  <svg viewBox="0 0 560 410" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 1: Two-panel comparison showing (top) status quo doc sprawl where isolated individuals prompt AI to generate disconnected docs that pile into a graveyard, versus (bottom) the living wordbase ecosystem where people jam together, review read requests, and connect docs to tickets and code.">
    <defs>
      <marker id="arrow3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#111111" />
      </marker>
      <marker id="arrow3-muted" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#666666" />
      </marker>
      <!-- Mini stick figure centered at (0,0) -->
      <g id="mini-person">
        <circle cx="0" cy="-12" r="4" fill="#ffe6ef" stroke="#111111" stroke-width="1.1" />
        <line x1="0" y1="-8" x2="0" y2="3" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
        <line x1="-6" y1="-3" x2="6" y2="-3" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
        <line x1="0" y1="3" x2="-5" y2="12" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
        <line x1="0" y1="3" x2="5" y2="12" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
      </g>
      <!-- Tiny doc icon -->
      <g id="tiny-doc">
        <rect x="-7" y="-9" width="14" height="18" fill="#ffe6ef" stroke="#666666" stroke-width="1" />
        <line x1="-4" y1="-4" x2="4" y2="-4" stroke="#666666" stroke-width="0.8" />
        <line x1="-4" y1="0" x2="4" y2="0" stroke="#666666" stroke-width="0.8" />
        <line x1="-4" y1="4" x2="2" y2="4" stroke="#666666" stroke-width="0.8" />
      </g>
      <!-- Tiny tombstone icon -->
      <g id="tombstone">
        <path d="M -9 10 L -9 -2 A 9 9 0 0 1 9 -2 L 9 10 Z" fill="#ffe6ef" stroke="#666666" stroke-width="1.1" />
        <line x1="-12" y1="10" x2="12" y2="10" stroke="#666666" stroke-width="1" />
        <line x1="-4" y1="-1" x2="4" y2="-1" stroke="#888888" stroke-width="0.8" />
        <line x1="-3" y1="3" x2="3" y2="3" stroke="#888888" stroke-width="0.8" />
      </g>
    </defs>

    <!-- ========== PANEL A: STATUS QUO (DOC SPRAWL) ========== -->
    <text x="6" y="16" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#555555">a. status quo: doc sprawl</text>

    <!-- Solo people each prompting AI separately -->
    <use href="#mini-person" transform="translate(36, 56)" />
    <use href="#mini-person" transform="translate(36, 94)" />

    <line x1="50" y1="54" x2="94" y2="54" stroke="#666666" stroke-width="1" marker-end="url(#arrow3-muted)" />
    <line x1="50" y1="92" x2="94" y2="92" stroke="#666666" stroke-width="1" marker-end="url(#arrow3-muted)" />

    <!-- AI boxes -->
    <rect x="98" y="42" width="32" height="22" fill="#ffe6ef" stroke="#666666" stroke-width="1" />
    <text x="114" y="57" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#444444">AI</text>
    <rect x="98" y="80" width="32" height="22" fill="#ffe6ef" stroke="#666666" stroke-width="1" />
    <text x="114" y="95" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#444444">AI</text>

    <!-- Explosion of scattered 1-shot docs -->
    <line x1="130" y1="53" x2="180" y2="44" stroke="#666666" stroke-width="1" marker-end="url(#arrow3-muted)" />
    <line x1="130" y1="55" x2="180" y2="66" stroke="#666666" stroke-width="1" marker-end="url(#arrow3-muted)" />
    <line x1="130" y1="90" x2="180" y2="82" stroke="#666666" stroke-width="1" marker-end="url(#arrow3-muted)" />
    <line x1="130" y1="92" x2="180" y2="100" stroke="#666666" stroke-width="1" marker-end="url(#arrow3-muted)" />

    <use href="#tiny-doc" transform="translate(196, 40) rotate(-7)" />
    <use href="#tiny-doc" transform="translate(230, 50) rotate(7)" />
    <use href="#tiny-doc" transform="translate(198, 72) rotate(-4)" />
    <use href="#tiny-doc" transform="translate(232, 84) rotate(8)" />
    <use href="#tiny-doc" transform="translate(202, 98) rotate(-6)" />
    <!-- criss-crossing self-references between AI-generated docs -->
    <line x1="204" y1="43" x2="222" y2="48" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <line x1="224" y1="58" x2="206" y2="69" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <line x1="206" y1="76" x2="224" y2="82" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <line x1="224" y1="90" x2="210" y2="96" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <line x1="198" y1="50" x2="198" y2="62" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <text x="214" y="118" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9" fill="#666666">1-shot docs (cross-referencing)</text>

    <!-- Dashed arrows drifting into graveyard -->
    <line x1="248" y1="68" x2="310" y2="68" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" marker-end="url(#arrow3-muted)" />

    <!-- Graveyard -->
    <use href="#tombstone" transform="translate(332, 70)" />
    <use href="#tombstone" transform="translate(358, 76)" />
    <use href="#tombstone" transform="translate(384, 70)" />
    <text x="358" y="102" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#555555">doc graveyard</text>

    <!-- Ambiguous / unclear link to codebase -->
    <line x1="402" y1="68" x2="458" y2="68" stroke="#888888" stroke-width="1" stroke-dasharray="2,3" marker-end="url(#arrow3-muted)" />
    <text x="430" y="61" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#666666">? ? ?</text>
    <text x="430" y="83" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="8.5" fill="#777777">which version?</text>

    <!-- Codebase on far right -->
    <g stroke="#777777" stroke-width="1.1" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 466 56 L 466 78 C 466 82 510 82 510 78 L 510 56" />
      <ellipse cx="488" cy="56" rx="22" ry="6" />
    </g>
    <text x="488" y="74" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="9.5" fill="#555555">&lt;/&gt;</text>
    <text x="488" y="96" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">codebase</text>

    <!-- Horizontal divider between Panel A and Panel B -->
    <line x1="6" y1="130" x2="554" y2="130" stroke="#c9a7b5" stroke-width="1" />

    <!-- ========== PANEL B: LIVING WORDBASE ECOSYSTEM ========== -->
    <text x="6" y="149" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">b. living wordbase ecosystem</text>
    <rect x="466" y="137" width="82" height="18" fill="#ffe6ef" stroke="#777777" stroke-width="0.9" stroke-dasharray="3,2" />
    <text x="507" y="149" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9" fill="#555555">AI = optional</text>

    <g transform="translate(0, 160)">
      <!-- ROW 1: living branch (people jamming) -> ready doc (checklist) -> read request (assigned review) -> wordbase -->
      <rect x="53" y="-6" width="24" height="13" fill="#ffe6ef" stroke="#777777" stroke-width="0.9" stroke-dasharray="2,2" />
      <text x="65" y="4" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="8.5" fill="#555555">AI</text>
      <use href="#mini-person" transform="translate(24, 48)" />
      <use href="#mini-person" transform="translate(106, 48)" />

      <g stroke="#111111" stroke-width="1.2" fill="none" stroke-linecap="round" stroke-linejoin="round">
        <path d="M 65 58 C 65 46, 64 38, 62 24" />
        <path d="M 64 46 C 55 42, 48 34, 41 26" />
        <path d="M 64 40 C 73 36, 82 30, 89 22" />
        <path d="M 53 38 C 51 30, 53 22, 55 16" />
        <path d="M 75 34 C 81 28, 83 20, 81 14" />
        <path d="M 65 51 C 73 50, 81 47, 87 42" />
        <path d="M 41 26 C 35 24, 34 18, 40 18 C 44 18, 44 23, 41 26 Z" fill="#ffe6ef" />
        <path d="M 55 16 C 50 12, 53 7, 58 10 C 61 12, 59 16, 55 16 Z" fill="#ffe6ef" />
        <path d="M 62 24 C 58 18, 64 13, 67 18 C 69 21, 65 24, 62 24 Z" fill="#ffe6ef" />
        <path d="M 81 14 C 79 8, 86 8, 87 13 C 87 16, 83 16, 81 14 Z" fill="#ffe6ef" />
        <path d="M 89 22 C 93 17, 99 20, 95 25 C 93 27, 90 25, 89 22 Z" fill="#ffe6ef" />
        <path d="M 87 42 C 92 39, 96 43, 92 46 C 89 47, 87 45, 87 42 Z" fill="#ffe6ef" />
      </g>
      <text x="65" y="75" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" fill="#000000"><tspan font-weight="bold">living</tspan> branch</text>
      <text x="65" y="88" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">(people jamming)</text>

      <line x1="120" y1="42" x2="154" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow3)" />

      <!-- Ready doc with checklist boxes + tiny optional AI pill -->
      <rect x="172" y="0" width="24" height="13" fill="#ffe6ef" stroke="#777777" stroke-width="0.9" stroke-dasharray="2,2" />
      <text x="184" y="10" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="8.5" fill="#555555">AI</text>
      <g stroke="#111111" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round">
        <path d="M 167 17 L 191 17 L 200 26 L 200 57 L 167 57 Z" />
        <path d="M 191 17 L 191 26 L 200 26" fill="none" />
        <rect x="172" y="29" width="5" height="5" stroke-width="0.9" />
        <line x1="180" y1="32" x2="194" y2="32" stroke-width="1" />
        <rect x="172" y="38" width="5" height="5" stroke-width="0.9" />
        <line x1="180" y1="41" x2="194" y2="41" stroke-width="1" />
        <rect x="176" y="46" width="4.5" height="4.5" stroke-width="0.9" />
        <line x1="183" y1="48.5" x2="194" y2="48.5" stroke-width="1" />
      </g>
      <text x="184" y="75" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" fill="#000000">ready doc</text>
      <text x="184" y="88" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">(checklist)</text>

      <line x1="212" y1="42" x2="250" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow3)" />

      <!-- Read request (doc + assigned reviewer) + tiny optional AI pill -->
      <rect x="280" y="0" width="24" height="13" fill="#ffe6ef" stroke="#777777" stroke-width="0.9" stroke-dasharray="2,2" />
      <text x="292" y="10" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="8.5" fill="#555555">AI</text>
      <g stroke="#111111" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round">
        <path d="M 264 21 L 284 21 L 291 28 L 291 54 L 264 54 Z" />
        <path d="M 284 21 L 284 28 L 291 28" fill="none" />
        <line x1="269" y1="33" x2="285" y2="33" stroke-width="1" />
        <line x1="269" y1="40" x2="286" y2="40" stroke-width="1" />
        <line x1="269" y1="47" x2="281" y2="47" stroke-width="1" />
      </g>
      <use href="#mini-person" transform="translate(310, 47)" />
      <text x="292" y="75" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" fill="#000000">read request</text>
      <text x="292" y="88" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">(assigned review)</text>

      <text x="366" y="34" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">✓ sign-off</text>
      <line x1="330" y1="42" x2="402" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow3)" />

      <!-- Wordbase stacked folders -->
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
      <text x="448" y="75" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#000000">wordbase</text>

      <!-- VERTICAL CONNECTOR: wordbase <-> codebase -->
      <line x1="434" y1="85" x2="434" y2="162" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow3)" />
      <rect x="366" y="110" width="22" height="13" fill="#ffe6ef" stroke="#777777" stroke-width="0.9" stroke-dasharray="2,2" />
      <text x="377" y="120" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="8.5" fill="#555555">AI</text>
      <text x="424" y="121" text-anchor="end" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#000000">tickets</text>
      <text x="424" y="134" text-anchor="end" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">(owned &amp; tracked)</text>

      <line x1="464" y1="164" x2="464" y2="87" stroke="#666666" stroke-width="1.1" stroke-dasharray="3,3" marker-end="url(#arrow3-muted)" />
      <text x="474" y="121" text-anchor="start" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">updates</text>
      <text x="474" y="134" text-anchor="start" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#666666">(if plans shift)</text>

      <!-- Codebase cylinder -->
      <g stroke="#444444" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round">
        <path d="M 420 178 L 420 205 C 420 210 476 210 476 205 L 476 178" />
        <ellipse cx="448" cy="178" rx="28" ry="7.5" />
      </g>
      <text x="448" y="199" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="11" fill="#333333">&lt;/&gt;</text>
      <text x="448" y="226" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="12" font-weight="bold" fill="#222222">codebase</text>

      <!-- Blue-sky sandbox -->
      <rect x="10" y="152" width="184" height="90" fill="none" stroke="#888888" stroke-width="1" stroke-dasharray="4,3" />
      <text x="102" y="166" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#666666">blue-sky sandbox</text>
      <g stroke="#555555" stroke-width="1.05" fill="#ffe6ef" stroke-linejoin="round" stroke-linecap="round">
        <path d="M 28 182 L 38 182 L 41 185 L 62 185 L 62 204 L 28 204 Z" />
        <rect x="35" y="175" width="18" height="12" transform="rotate(-4 44 181)" />
        <path d="M 26 187 L 64 187 L 62 204 L 28 204 Z" />
      </g>
      <text x="45" y="218" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#333333">isolated</text>
      <text x="45" y="229" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#333333">wordbase</text>

      <line x1="72" y1="188" x2="112" y2="188" stroke="#666666" stroke-width="1" marker-end="url(#arrow3-muted)" />
      <line x1="114" y1="197" x2="74" y2="197" stroke="#666666" stroke-width="1" marker-end="url(#arrow3-muted)" />
      <text x="93" y="183" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="8.5" fill="#666666">iterate</text>
      <rect x="82" y="203" width="22" height="13" fill="#ffe6ef" stroke="#777777" stroke-width="0.9" stroke-dasharray="2,2" />
      <text x="93" y="213" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="8.5" fill="#555555">AI</text>

      <g stroke="#555555" stroke-width="1.05" fill="#ffe6ef" stroke-linejoin="round">
        <path d="M 124 182 L 124 201 C 124 205 166 205 166 201 L 166 182" />
        <ellipse cx="145" cy="182" rx="21" ry="5.5" />
      </g>
      <text x="145" y="197" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="9" fill="#444444">&lt;/&gt;</text>
      <text x="145" y="218" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#333333">prototype</text>
      <text x="145" y="229" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#333333">codebase</text>

      <line x1="65" y1="152" x2="65" y2="97" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" marker-end="url(#arrow3-muted)" />
      <text x="72" y="128" text-anchor="start" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#666666">when ready</text>

      <!-- Clean orthogonal bottom feedback arrow: codebase -> blue-sky sandbox AND living branch -->
      <line x1="414" y1="194" x2="198" y2="194" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow3)" />
      <path d="M 218 194 L 218 114 L 106 114 L 106 96" fill="none" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow3)" />
      <use href="#mini-person" transform="translate(314, 174) scale(0.85)" />
      <text x="314" y="209" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">user testing / UAT</text>
      <text x="314" y="221" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">&amp; next ideas</text>
    </g>
  </svg>
  <figcaption><b>Figure 1:</b> Status quo doc sprawl (top) versus a living wordbase (bottom)—shifting AI from solo doc generation to supporting a shared workflow.</figcaption>
</figure>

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
  <svg viewBox="0 0 560 222" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 2: System diagram comparing the wordbase workflow (a wild leafy living branch, a folded-corner document read request, and stacked wordbase folders) in parallel with the codebase workflow (a git local branch, a code diff pull request, and a codebase repository).">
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
  <figcaption><b>Figure 2:</b> Parallel workflow between a living wordbase and a codebase.</figcaption>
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
  <svg viewBox="0 0 560 168" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 3: Stick-figure diagram showing an authoring team exchanging a tracked read request and feedback with an assigned reviewer on an adjacent feature, followed by an explicit sign-off arrow accepting the doc into the wordbase.">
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
  <figcaption><b>Figure 3:</b> The read-request loop between an authoring team and an assigned reviewer.</figcaption>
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
