---
layout: post
title: "rawdoc responsibly: the case for a living wordbase"
date: 2026-12-18
summary: "Design doc graveyards, read requests, and borrowing the social contract of codebases for team writing."
---

It's no secret that, along with an explosion in the amount of code generated, there is also an explosion in the generation of engineering design docs. Without a layer of social and technical infrastructure around how we share docs, the incentives reward spinning up new docs far more than reviewing, maintaining, or building on existing ones. This leaves everyone sending their design docs straight to the graveyard, making it unclear which version—if any—reflects what's actually in the codebase.

Team spirit = dampened all around. <svg width="22" height="24" viewBox="0 0 26 28" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="little sad ghost" style="display:inline-block; vertical-align:-0.28em; margin-left:3px;"><path d="M 5 24 L 5 12 A 8 8 0 0 1 21 12 L 21 24 Q 18.5 21 16 24 Q 13 21 10 24 Q 7.5 21 5 24 Z" fill="#ffe6ef" stroke="#111111" stroke-width="1.35" stroke-linejoin="round" /><circle cx="10" cy="13" r="1.15" fill="#111111" /><circle cx="16" cy="13" r="1.15" fill="#111111" /><path d="M 8.2 10.6 L 11 9.6" fill="none" stroke="#111111" stroke-width="1" stroke-linecap="round" /><path d="M 17.8 10.6 L 15 9.6" fill="none" stroke="#111111" stroke-width="1" stroke-linecap="round" /><path d="M 10.8 17.2 Q 13 15.2 15.2 17.2" fill="none" stroke="#111111" stroke-width="1.1" stroke-linecap="round" /></svg>

<figure class="post-figure">
  <svg viewBox="0 0 560 126" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 1: Status quo doc sprawl where isolated individuals prompt AI to generate cross-referencing 1-shot docs that pile into a doc graveyard, with an ambiguous link to the codebase.">
    <defs>
      <marker id="arrow1-muted" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#666666" />
      </marker>
      <g id="mini-person-1">
        <circle cx="0" cy="-12" r="4" fill="#ffe6ef" stroke="#111111" stroke-width="1.1" />
        <line x1="0" y1="-8" x2="0" y2="3" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
        <line x1="-6" y1="-3" x2="6" y2="-3" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
        <line x1="0" y1="3" x2="-5" y2="12" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
        <line x1="0" y1="3" x2="5" y2="12" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
      </g>
      <g id="tiny-doc">
        <rect x="-7" y="-9" width="14" height="18" fill="#ffe6ef" stroke="#666666" stroke-width="1" />
        <line x1="-4" y1="-4" x2="4" y2="-4" stroke="#666666" stroke-width="0.8" />
        <line x1="-4" y1="0" x2="4" y2="0" stroke="#666666" stroke-width="0.8" />
        <line x1="-4" y1="4" x2="2" y2="4" stroke="#666666" stroke-width="0.8" />
      </g>
      <g id="tombstone">
        <path d="M -9 10 L -9 -2 A 9 9 0 0 1 9 -2 L 9 10 Z" fill="#ffe6ef" stroke="#666666" stroke-width="1.1" />
        <line x1="-12" y1="10" x2="12" y2="10" stroke="#666666" stroke-width="1" />
        <line x1="-4" y1="-1" x2="4" y2="-1" stroke="#888888" stroke-width="0.8" />
        <line x1="-3" y1="3" x2="3" y2="3" stroke="#888888" stroke-width="0.8" />
      </g>
      <g id="sad-ghost">
        <path d="M -8 10 L -8 -2 A 8 8 0 0 1 8 -2 L 8 10 Q 5.5 7 3 10 Q 0 7 -3 10 Q -5.5 7 -8 10 Z" fill="#ffe6ef" stroke="#666666" stroke-width="1.25" stroke-linejoin="round" />
        <circle cx="-3" cy="-1" r="1.1" fill="#555555" />
        <circle cx="3" cy="-1" r="1.1" fill="#555555" />
        <path d="M -4.8 -3.4 L -2 -4.4" fill="none" stroke="#555555" stroke-width="0.95" stroke-linecap="round" />
        <path d="M 4.8 -3.4 L 2 -4.4" fill="none" stroke="#555555" stroke-width="0.95" stroke-linecap="round" />
        <path d="M -2.2 3.2 Q 0 1.2 2.2 3.2" fill="none" stroke="#555555" stroke-width="1" stroke-linecap="round" />
      </g>
    </defs>

    <!-- Solo people each prompting AI separately -->
    <use href="#mini-person-1" transform="translate(36, 46)" />
    <use href="#mini-person-1" transform="translate(36, 84)" />

    <line x1="50" y1="44" x2="94" y2="44" stroke="#666666" stroke-width="1" marker-end="url(#arrow1-muted)" />
    <line x1="50" y1="82" x2="94" y2="82" stroke="#666666" stroke-width="1" marker-end="url(#arrow1-muted)" />

    <!-- AI boxes -->
    <rect x="98" y="32" width="32" height="22" fill="#ffe6ef" stroke="#666666" stroke-width="1" />
    <text x="114" y="47" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#444444">AI</text>
    <rect x="98" y="70" width="32" height="22" fill="#ffe6ef" stroke="#666666" stroke-width="1" />
    <text x="114" y="85" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#444444">AI</text>

    <!-- Explosion of scattered 1-shot docs -->
    <line x1="130" y1="43" x2="180" y2="34" stroke="#666666" stroke-width="1" marker-end="url(#arrow1-muted)" />
    <line x1="130" y1="45" x2="180" y2="56" stroke="#666666" stroke-width="1" marker-end="url(#arrow1-muted)" />
    <line x1="130" y1="80" x2="180" y2="72" stroke="#666666" stroke-width="1" marker-end="url(#arrow1-muted)" />
    <line x1="130" y1="82" x2="180" y2="90" stroke="#666666" stroke-width="1" marker-end="url(#arrow1-muted)" />

    <use href="#tiny-doc" transform="translate(196, 30) rotate(-7)" />
    <use href="#tiny-doc" transform="translate(230, 40) rotate(7)" />
    <use href="#tiny-doc" transform="translate(198, 62) rotate(-4)" />
    <use href="#tiny-doc" transform="translate(232, 74) rotate(8)" />
    <use href="#tiny-doc" transform="translate(202, 88) rotate(-6)" />
    <line x1="204" y1="33" x2="222" y2="38" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <line x1="224" y1="48" x2="206" y2="59" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <line x1="206" y1="66" x2="224" y2="72" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <line x1="224" y1="80" x2="210" y2="86" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <line x1="198" y1="40" x2="198" y2="52" stroke="#888888" stroke-width="0.9" stroke-dasharray="2,2" />
    <text x="214" y="108" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9" fill="#666666">1-shot docs (cross-referencing)</text>

    <!-- Dashed arrow drifting into graveyard -->
    <line x1="248" y1="58" x2="310" y2="58" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" marker-end="url(#arrow1-muted)" />

    <!-- Graveyard + hovering sad ghosts -->
    <use href="#sad-ghost" transform="translate(340, 31) rotate(-6) scale(0.72)" />
    <use href="#sad-ghost" transform="translate(375, 25) rotate(6) scale(0.8)" />
    <use href="#tombstone" transform="translate(332, 60)" />
    <use href="#tombstone" transform="translate(358, 66)" />
    <use href="#tombstone" transform="translate(384, 60)" />
    <text x="358" y="92" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#555555">doc graveyard</text>

    <!-- Ambiguous / unclear link to codebase -->
    <line x1="402" y1="58" x2="458" y2="58" stroke="#888888" stroke-width="1" stroke-dasharray="2,3" marker-end="url(#arrow1-muted)" />
    <text x="430" y="51" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#666666">? ? ?</text>
    <text x="430" y="73" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="8.5" fill="#777777">which version?</text>

    <!-- Codebase on far right -->
    <g stroke="#777777" stroke-width="1.1" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 466 46 L 466 68 C 466 72 510 72 510 68 L 510 46" />
      <ellipse cx="488" cy="46" rx="22" ry="6" />
    </g>
    <text x="488" y="64" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="9.5" fill="#555555">&lt;/&gt;</text>
    <text x="488" y="86" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10" fill="#555555">codebase</text>
  </svg>
</figure>

## the missing social contract

Design doc graveyards happen when there isn't a social contract that:

- Design docs are actually reviewed—meaning someone is responsible for reviewing them on a set timeline and valued for doing so.
- Authors execute on what's in their design doc, with clear ownership over portions of the articulated design.

Without that shared norm, design docs turn into a quiet land grab: once someone releases a doc, the incentives favor planting a flag with a new doc of your own based on it rather than reviewing or contributing to the existing one. Even when the codebase isn't there to execute on them yet, the graveyard keeps growing.

Here's one proposal for lifting spirits <svg width="24" height="24" viewBox="0 0 28 28" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="little happy ghost" style="display:inline-block; vertical-align:-0.28em; margin:0 2px;"><path d="M 6 23 L 6 11 A 8 8 0 0 1 22 11 L 22 23 Q 19.5 20 17 23 Q 14 20 11 23 Q 8.5 20 6 23 Z" fill="#ffe6ef" stroke="#111111" stroke-width="1.35" stroke-linejoin="round" /><path d="M 6 14 Q 2.5 12.5 3.5 9.5" fill="none" stroke="#111111" stroke-width="1.25" stroke-linecap="round" /><path d="M 22 14 Q 25.5 12.5 24.5 9.5" fill="none" stroke="#111111" stroke-width="1.25" stroke-linecap="round" /><path d="M 9.3 12 Q 10.8 10 12.3 12" fill="none" stroke="#111111" stroke-width="1.15" stroke-linecap="round" /><path d="M 15.7 12 Q 17.2 10 18.7 12" fill="none" stroke="#111111" stroke-width="1.15" stroke-linecap="round" /><path d="M 11.4 14.8 Q 14 17.3 16.6 14.8" fill="none" stroke="#111111" stroke-width="1.15" stroke-linecap="round" /></svg>: living documents that comprise a "wordbase."

## from living branch to wordbase

In a codebase, a pull request is valued for how isolated the changes are, how well they are situated within the broader system, and how well they reuse existing infrastructure. It must also be reviewed—typically by an assigned reviewer—before entering the codebase. And there are plenty of tools that track and assign changes, like ticket tracking in Atlassian or ServiceNow.

Similarly, a wordbase would comprise words, documents, or folders of documents, updated through read requests—with, you guessed it, an assigned reviewer. Assigned doc reviewers are already in place in plenty of teams, of course, but here the review acts as a real barrier to entry into the wordbase. Just like code in pull requests, docs in read requests would also be valued for:

- **Isolation**: how cleanly scoped the proposed changes are.
- **Context**: how well they are situated within the broader system of projects—building on existing work rather than reinventing it, and crediting earlier contributors as authors when the core functionality builds on work already in the wordbase or codebase.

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
    <!-- Wild leafy living branch + two people holding hands centered around (145, 36) -->
    <g stroke="#111111" stroke-width="1.2" fill="none" stroke-linecap="round" stroke-linejoin="round">
      <path d="M 145 44 C 145 36, 144 30, 142 20" />
      <path d="M 144 38 C 135 34, 128 28, 121 22" />
      <path d="M 144 34 C 153 30, 162 26, 169 20" />
      <path d="M 133 31 C 131 24, 133 18, 135 13" />
      <path d="M 155 29 C 161 24, 163 18, 161 12" />
      <path d="M 121 22 C 115 20, 114 15, 120 15 C 124 15, 124 19, 121 22 Z" fill="#ffe6ef" />
      <path d="M 135 13 C 130 9, 133 5, 138 8 C 141 10, 139 13, 135 13 Z" fill="#ffe6ef" />
      <path d="M 142 20 C 138 15, 144 11, 147 15 C 149 18, 145 20, 142 20 Z" fill="#ffe6ef" />
      <path d="M 161 12 C 159 7, 166 7, 167 11 C 167 14, 163 14, 161 12 Z" fill="#ffe6ef" />
      <path d="M 169 20 C 173 15, 179 18, 175 22 C 173 24, 170 22, 169 20 Z" fill="#ffe6ef" />
    </g>
    <g stroke="#111111" stroke-width="1.15" fill="none" stroke-linecap="round">
      <circle cx="134" cy="39" r="3.8" fill="#ffe6ef" />
      <line x1="134" y1="42.8" x2="134" y2="52" />
      <line x1="127" y1="47" x2="134" y2="47" />
      <line x1="134" y1="52" x2="129" y2="60" />
      <line x1="134" y1="52" x2="138" y2="60" />
      <circle cx="156" cy="39" r="3.8" fill="#ffe6ef" />
      <line x1="156" y1="42.8" x2="156" y2="52" />
      <line x1="156" y1="47" x2="163" y2="47" />
      <line x1="156" y1="52" x2="152" y2="60" />
      <line x1="156" y1="52" x2="161" y2="60" />
      <path d="M 134 47 Q 145 51 156 47" />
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
</figure>

By **living** branch, I mean a shared set of rough draft documents that people think together, or **jam**, in. The doc that eventually gets checked in might comprise a lot of "commits" by various team members, a result of joyful jamming.

I do research in tech policy and law, and my absolute favorite part of doing research is when my co-authors and I are jamming on the keyboard together in real time—mutually suggesting edits and adding thoughts onto a document as we go. The final paper comes out of a process where we situate our thoughts in light of each other's. Valuing this process—which often looks like a lot of bullet points, suggested edits, and semi-complete sentences—over polish helps maintain executional honesty.

## checking in the doc

When a team (or an individual) jamming on the living branch decides their doc is ready to be checked in to the wordbase, there are a few items on the checklist before a read request can be submitted:

<ul class="checklist">
  <li>Who owns which part of the execution.</li>
  <li>When the feature(s) will be ready and in what form.
    <ul class="checklist">
      <li>If things change, how that will be represented back in the wordbase.</li>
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
</figure>

Someone working on a different feature—or a feature that the proposed change could touch—would be responsible for reviewing the document. That reviewer has some incentive to respond to it because:

- The authoring team is expected to actually execute on it.
- The words in a read request are isolated changes to the design, situated in the context of the reviewer's own features.
- Other reviewers are reciprocating on their own read requests.

Just like pull requests, these read requests would be tracked and assigned in tooling, with responding considered a key part of how team contributions are recognized.

## making room to think big

Of course, there is a time and place for documents meant for thinking through blue-sky ideas that may not be executed yet, or that shouldn't be forced onto a strict timeline. These ideas can belong in an isolated wordbase. In software engineering, research repos and production codebases are often split for the same reason.

## rawdoccing responsibly

Finally, this is no holier-than-thou moment. I have sent my fair share of one-shot AI-generated design docs. When we spend all day talking to AI, it's easy to lose the capacity to speak to or listen to others. Opening to others and their proposals requires changing the social infrastructure around how we write. One way to do that? Supporting living wordbases and rawdoccing responsibly.

<figure class="post-figure">
  <svg viewBox="0 0 560 254" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Figure 4: The living wordbase ecosystem where people hold hands and jam on a living branch, submit a checked ready doc for assigned review, check it into the wordbase, generate owned tickets into the codebase, and loop user testing back to new ideas.">
    <defs>
      <marker id="arrow4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#111111" />
      </marker>
      <marker id="arrow4-muted" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#666666" />
      </marker>
      <g id="mini-person-4">
        <circle cx="0" cy="-12" r="4" fill="#ffe6ef" stroke="#111111" stroke-width="1.1" />
        <line x1="0" y1="-8" x2="0" y2="3" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
        <line x1="-6" y1="-3" x2="6" y2="-3" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
        <line x1="0" y1="3" x2="-5" y2="12" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
        <line x1="0" y1="3" x2="5" y2="12" stroke="#111111" stroke-width="1.1" stroke-linecap="round" />
      </g>
    </defs>

    <!-- ROW 1: living branch (two people holding hands) -> ready doc -> read request -> wordbase -->
    <g stroke="#111111" stroke-width="1.2" fill="none" stroke-linecap="round" stroke-linejoin="round">
      <path d="M 65 44 C 65 36, 64 30, 62 20" />
      <path d="M 64 38 C 55 34, 48 28, 41 22" />
      <path d="M 64 34 C 73 30, 82 26, 89 20" />
      <path d="M 53 31 C 51 24, 53 18, 55 13" />
      <path d="M 75 29 C 81 24, 83 18, 81 12" />
      <path d="M 41 22 C 35 20, 34 15, 40 15 C 44 15, 44 19, 41 22 Z" fill="#ffe6ef" />
      <path d="M 55 13 C 50 9, 53 5, 58 8 C 61 10, 59 13, 55 13 Z" fill="#ffe6ef" />
      <path d="M 62 20 C 58 15, 64 11, 67 15 C 69 18, 65 20, 62 20 Z" fill="#ffe6ef" />
      <path d="M 81 12 C 79 7, 86 7, 87 11 C 87 14, 83 14, 81 12 Z" fill="#ffe6ef" />
      <path d="M 89 20 C 93 15, 99 18, 95 22 C 93 24, 90 22, 89 20 Z" fill="#ffe6ef" />
    </g>

    <g stroke="#111111" stroke-width="1.15" fill="none" stroke-linecap="round">
      <circle cx="54" cy="40" r="3.8" fill="#ffe6ef" />
      <line x1="54" y1="43.8" x2="54" y2="54" />
      <line x1="47" y1="48" x2="54" y2="48" />
      <line x1="54" y1="54" x2="49" y2="62" />
      <line x1="54" y1="54" x2="58" y2="62" />
      <circle cx="76" cy="40" r="3.8" fill="#ffe6ef" />
      <line x1="76" y1="43.8" x2="76" y2="54" />
      <line x1="76" y1="48" x2="83" y2="48" />
      <line x1="76" y1="54" x2="72" y2="62" />
      <line x1="76" y1="54" x2="81" y2="62" />
      <path d="M 54 48 Q 65 52 76 48" />
    </g>
    <text x="65" y="75" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" fill="#000000"><tspan font-weight="bold">living</tspan> branch</text>
    <text x="65" y="88" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">(jamming)</text>

    <line x1="120" y1="42" x2="154" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow4)" />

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

    <line x1="212" y1="42" x2="250" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow4)" />

    <g stroke="#111111" stroke-width="1.2" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 264 21 L 284 21 L 291 28 L 291 54 L 264 54 Z" />
      <path d="M 284 21 L 284 28 L 291 28" fill="none" />
      <line x1="269" y1="33" x2="285" y2="33" stroke-width="1" />
      <line x1="269" y1="40" x2="286" y2="40" stroke-width="1" />
      <line x1="269" y1="47" x2="281" y2="47" stroke-width="1" />
    </g>
    <use href="#mini-person-4" transform="translate(310, 47)" />
    <text x="292" y="75" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" fill="#000000">read request</text>
    <text x="292" y="88" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">(assigned review)</text>

    <text x="366" y="34" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">✓ sign-off</text>
    <line x1="330" y1="42" x2="402" y2="42" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow4)" />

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
    <line x1="434" y1="85" x2="434" y2="162" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow4)" />
    <text x="424" y="121" text-anchor="end" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#000000">tickets</text>
    <text x="424" y="134" text-anchor="end" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">(owned &amp; tracked)</text>

    <line x1="464" y1="164" x2="464" y2="87" stroke="#666666" stroke-width="1.1" stroke-dasharray="3,3" marker-end="url(#arrow4-muted)" />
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

    <line x1="72" y1="188" x2="112" y2="188" stroke="#666666" stroke-width="1" marker-end="url(#arrow4-muted)" />
    <line x1="114" y1="197" x2="74" y2="197" stroke="#666666" stroke-width="1" marker-end="url(#arrow4-muted)" />
    <text x="93" y="183" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="8.5" fill="#666666">iterate</text>

    <g stroke="#555555" stroke-width="1.05" fill="#ffe6ef" stroke-linejoin="round">
      <path d="M 124 182 L 124 201 C 124 205 166 205 166 201 L 166 182" />
      <ellipse cx="145" cy="182" rx="21" ry="5.5" />
    </g>
    <text x="145" y="197" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="9" fill="#444444">&lt;/&gt;</text>
    <text x="145" y="218" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#333333">prototype</text>
    <text x="145" y="229" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#333333">codebase</text>

    <line x1="65" y1="152" x2="65" y2="97" stroke="#888888" stroke-width="1" stroke-dasharray="3,3" marker-end="url(#arrow4-muted)" />
    <text x="72" y="128" text-anchor="start" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#666666">when ready</text>

    <!-- Solid orthogonal bottom feedback arrow: codebase -> blue-sky sandbox AND living branch -->
    <line x1="414" y1="194" x2="198" y2="194" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow4)" />
    <path d="M 218 194 L 218 114 L 106 114 L 106 96" fill="none" stroke="#111111" stroke-width="1.2" marker-end="url(#arrow4)" />
    <use href="#mini-person-4" transform="translate(314, 174) scale(0.85)" />
    <text x="314" y="209" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">user testing</text>
    <text x="314" y="221" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">&amp; next ideas</text>
  </svg>
</figure>
