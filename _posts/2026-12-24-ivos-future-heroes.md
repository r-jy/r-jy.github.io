---
layout: post
title: "the future of technical ai governance: frontier labs as independent overseers?"
date: 2026-12-24
subtitle: 'with <a href="https://inyoungcheong.github.io">Inyoung Cheong</a>'
summary: "On California's SB 813, Independent Verification Organizations, AI insurance, and frontier-lab mutuals."
---

The primary language of AI governance is fast becoming technical. Instead of traditional policy vehicles like licensing or disclosure, policy debates now turn on evaluations, model audits, and formal guarantees as modes of AI oversight. The aim is to steer the technical specifications of AI systems so that they verifiably meet safety requirements. Who will exercise this technical judgment on the public's behalf?

<style>
.margin-row {
  display: flex;
  align-items: flex-start;
  gap: 24px;
  margin: 12px 0;
}
.margin-main {
  flex: 1;
  min-width: 0;
}
.margin-main p:first-child {
  margin-top: 0;
}
.margin-main p:last-child {
  margin-bottom: 0;
}
.margin-note {
  width: 156px;
  flex-shrink: 0;
  padding-left: 14px;
  border-left: 1px dotted #bfa1ae;
  text-align: center;
  font-size: 11.5px;
  line-height: 1.35;
  color: #444444;
  padding-top: 2px;
}
.margin-quote {
  display: block;
  margin-top: 5px;
  font-size: 10.5px;
  line-height: 1.35;
  font-style: italic;
  color: #666666;
  text-align: left;
}
.margin-note svg {
  width: 68px;
  height: auto;
  display: block;
  margin: 0 auto 5px;
}
.margin-timeline {
  position: relative;
}
.timeline-connectors {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: visible;
}
.margin-card {
  position: relative;
}
.squig-draw {
  transition: stroke-dashoffset 0.85s ease-out;
}
.squig-draw-long {
  transition: stroke-dashoffset 1.05s ease-out;
}
.squig-fade {
  transition: opacity 0.45s ease-out;
}
@media (max-width: 600px) {
  .margin-row {
    flex-direction: column;
    gap: 8px;
  }
  .margin-note {
    width: auto;
    display: flex;
    align-items: center;
    gap: 10px;
    text-align: left;
    padding: 6px 0 6px 12px;
  }
  .margin-note svg {
    width: 46px;
    margin: 0;
    flex-shrink: 0;
  }
  .timeline-connectors {
    display: none;
  }
}
</style>

## california as an example

In California, Independent Verification Organizations (IVOs) have emerged as central actors in AI oversight.

They are mentioned over **200 times** in California's November 2026 AI safety legislative report and are the eponymous subject of [SB 813](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB813), titled as *Independent Verification Organizations*, which was signed into law by Governor Newsom in September 2026.

## ... but what are they?

In California's newly passed bill SB 813, an IVO is "an AI auditor that is designated … as having demonstrated expertise in assessing the risks posed by an AI system or model and identifying the metrics and methodologies that form the basis for that assessment."

But IVOs were not always called IVOs. When SB 813 was first introduced in 2025, the subject of the bill was a multi-stakeholder regulatory organization (MRO). An MRO is in charge of many of the same tasks as an IVO, including setting standards, collecting data, and creating metrics. Notably, the bill was itself [sponsored](https://leginfo.legislature.ca.gov/faces/billAnalysisClient.xhtml?bill_id=202520260SB813) by Fathom, an organization that positioned itself to become an MRO (or, perhaps, now, IVO) under the bill's framework.

<figure class="post-figure squig-stage" data-stage="1">
  <svg viewBox="0 0 560 90" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Part 1 of the roundabout line: independent oversight is delegated to IVOs (candidate: Fathom), with a dotted line hinting the chain continues.">
    <!-- Box: independent oversight -->
    <rect x="14" y="34" width="120" height="36" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
    <text x="74" y="50" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">independent</text>
    <text x="74" y="63" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">oversight</text>

    <!-- Animated Segment 1: independent oversight -> IVOs -->
    <path class="squig-draw" data-delay="120" d="M 134 52 C 164 34, 198 70, 226 53"
          fill="none" stroke="#111111" stroke-width="1.35" stroke-linecap="round" />
    <polygon class="squig-fade" data-delay="820" points="227,53 220,50.5 221.5,56.5" fill="#111111" />
    <text class="squig-fade" data-delay="360" x="182" y="79" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" font-style="italic" fill="#555555">delegated to</text>

    <!-- Waypoint 1: IVOs -->
    <g class="squig-fade" data-delay="760">
      <circle cx="232" cy="52" r="3.5" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
      <text x="232" y="21" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#000000">IVOs</text>
      <text x="232" y="33" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9" fill="#555555">(candidate: Fathom)</text>
    </g>

    <!-- Faint continuation hint -->
    <path class="squig-fade" data-delay="960" d="M 238 52 C 258 42, 276 44, 294 52"
          fill="none" stroke="#999999" stroke-width="1.1" stroke-dasharray="2,3" stroke-linecap="round" />
  </svg>
</figure>

And, true to its title, SB 813 centers on the governmental process of designating IVOs rather than how they evaluate frontier models. A state agency must consider, at a minimum, an applicant's ability to assess AI risks, technical expertise, conflicts of interest, and independence from the companies being assessed. The bill says little about the content of an audit. IVO applicants propose their own metrics and methodologies, and the bill sets no standard for their adequacy.

Anthropic has been an [open supporter](https://subscriber.politicopro.com/article/2026/08/exclusive-anthropic-backs-california-ai-safety-bills-01053810?site=pro&prod=alert&prodname=alertmail&linktype=article&source=email) of SB 813. And, last September, OpenAI [announced](https://openai.com/index/ai-policy-window/) its support for IVOs' independent safety assessments. But going through a verification process inevitably incurs costs for both IVOs and developers. Developers might need to make unwanted disclosures of company secrets to IVOs. IVOs' unfavorable findings could pressure a developer to delay a product release. Moreover, the developers would have to pay the IVO's verification costs.

Then, why would frontier AI labs welcome voluntary independent certification despite the costs?

## the legal carrots fall

In SB 813, IVO verification is a voluntary *service*. While a government agency would come up with the criteria for qualification as an IVO, AI companies themselves would pay for an IVO evaluation and choose which IVO evaluates them.

<div class="margin-timeline">
<svg class="timeline-connectors" aria-hidden="true"></svg>

<div class="margin-row">
  <div class="margin-main">
    <p>But one earlier version of the bill (<a href="https://leginfo.legislature.ca.gov/faces/billVersionsCompareClient.xhtml?bill_id=202520260SB813&amp;cversion=20250SB81398AMD">marked-up comparison</a>) promised a very strong legal incentive: liability immunity. In the first iteration of the bill from March 2025, an IVO (then called an MRO) could certify AI developers and certify/decertify AI models. A developer with a certified model had an affirmative defense to claims of personal injury or property damage.</p>
    <p>This version offered developers a clear bargain. If a developer does due diligence prior to the model release through an MRO, MRO certification gives them a shield in future lawsuits. Lawsuits of this kind can bring heavy legal costs and lasting reputational damage. Character.AI, for example, <a href="https://blog.character.ai/an-update-on-character-ai/">filed for bankruptcy</a> nine months after agreeing to <a href="https://fortune.com/2026/01/08/google-character-ai-settle-lawsuits-teenage-child-suicides-chatbots/">settle lawsuits</a> over teen suicides allegedly linked to its chatbots. Given these risks, that protection might have been worth the upfront cost of certification.</p>
  </div>
  <aside class="margin-note" aria-label="Margin annotation: March 2025 affirmative defense, fell to May 2025">
    <div class="margin-card">
      <span><b>mar 2025</b><br>affirmative defense</span>
      <span class="margin-quote">“it shall be an affirmative defense to liability that the [model or application] was certified by an MRO at the time of the plaintiff’s injuries.”</span>
    </div>
  </aside>
</div><!-- /margin-row -->

However, this strong incentive didn't materialize into the legislative text.

<div class="margin-row">
  <div class="margin-main">
    <p>In May 2025, lawmakers narrowed that protection to a <em>rebuttable presumption of reasonable care</em>, which was weaker than an affirmative defense. The change followed objections from civil society groups. The Senate Judiciary Committee warned of "<a href="https://sjud.senate.ca.gov/system/files/2025-04/sb-813-mcnerney-sjud-analysis.pdf">near total immunity</a>." For example, if a certified self-driving car killed a pedestrian—even stemming from safety issues disclosed during certification—the family could not sue the company. With this amendment, certification would give the developer the benefit of an initial assumption that it acted with reasonable care, but the injured party could overturn the assumption with contrary evidence.</p>
  </div>
  <aside class="margin-note squig-stage" aria-label="Margin annotation: May 2025 rebuttable presumption, fell to January 2026">
    <div class="margin-card">
      <span class="squig-fade" data-delay="60"><b>may 2025</b><br>rebuttable presumption</span>
      <span class="margin-quote squig-fade" data-delay="120">“there shall be a rebuttable presumption of due care on the part of the developer if the [model or application] was certified by an MRO...”</span>
    </div>
  </aside>
</div><!-- /margin-row -->

<div class="margin-row">
  <div class="margin-main">
    <p>Ultimately, the rebuttable presumption of reasonable care was also <a href="https://apcp.assembly.ca.gov/system/files/2026-06/sb-813-mcnerney-apcp-analysis.pdf">removed in January 2026</a>. The bill that CA Governor Newsom signed no longer explicitly grants regulated entities legal immunity when they are certified by an IVO. Instead, evaluations or audits conducted by IVOs would be "relevant to, but not conclusive of," a lawsuit over AI harm (§ 8898.4(b)), in language <a href="https://apcp.assembly.ca.gov/system/files/2026-06/sb-813-mcnerney-apcp-analysis.pdf">added in the Assembly</a>. A developer could present the audit as a sign of reasonable care, with no guarantee about its weight in court.</p>
  </div>
  <aside class="margin-note squig-stage" aria-label="Margin annotation: January 2026 relevant evidence">
    <div class="margin-card">
      <span class="squig-fade" data-delay="60"><b>jan 2026</b><br>relevant evidence</span>
      <span class="margin-quote squig-fade" data-delay="120">“the fact that an audit has been performed on the system or model ... is relevant to, but not conclusive of, the action.”</span>
    </div>
  </aside>
</div><!-- /margin-row -->

</div><!-- /margin-timeline -->

But could an IVO audit still be an attractive service?

## another carrot ripens: the role of the emerging ai insurance industry

Governments and courts may not be the only actors that would rely on the technical evaluations of IVOs to evaluate model providers. An emerging AI insurance industry is also looking for technical evaluations on which it can underwrite risk, including the risks that might come with lawsuits. One short paragraph in [California's AI safety report](https://www.govops.ca.gov/wp-content/uploads/sites/11/2026/11/FINAL_-AI-Safety-in-2026-and-Beyond-v2.pdf) also notes that *"IVOs should also produce reports that are available to users, customers, developers, insurers, investors, funders, company directors, oversight bodies, and the public."* And a [report by Fathom](https://fathom.cdn.prismic.io/fathom/aULIU3NYClf9oW4F_fathom-ivo-report.pdf), a policy non-profit and a primary sponsor of SB 813, notes that: *"[i]n the absence of federal action, states should move to authorize IVO frameworks and support the emerging AI assurance marketplace."*

But catastrophic AI risk is especially hard to insure, because a failure at one of a few model providers could [trigger claims across every industry](https://ir.lawnet.fordham.edu/flr/vol95/iss3/10/) at once. Some [major existing insurers have asked regulators to let them exclude AI risks](https://techcrunch.com/2025/11/23/ai-is-too-risky-to-insure-say-people-whose-job-is-insuring-risk/) from corporate policies.

Meanwhile, a new AI insurance market is emerging, and [one AI law firm has already bought malpractice insurance for its AI agents](https://www.nytimes.com/2026/11/07/business/dealbook/crosby-ai-agent-liability-malpractice-insurance.html).

Some of these aspiring insurers, like [AIUC](https://www.aiuc.com/) (Artificial Intelligence Underwriting Company), aim also to provide AI standards and evaluations on top of insurance. AIUC has also funded [AVERI](https://fortune.com/2026/01/15/former-openai-policy-chief-creates-nonprofit-institute-calls-for-independent-safety-audits-of-frontier-ai-models/), an organization that also aims to provide third-party evaluations and audits of frontier models. Both were founded by previous employees of frontier labs.

Both AIUC and AVERI may be in the running as IVO candidates. Indeed, one of SB 813's criteria for IVO qualification requires only "independence from the party being assessed" (§ 8898.1(c)(2)(D)). Under this narrow test, organizations like AIUC and AVERI—an organization that also aims to provide third-party evaluations and audits of frontier models—could have close ties to industry and still count as independent from a particular firm they are assessing.

<figure class="post-figure squig-stage" data-stage="2">
  <svg viewBox="0 0 560 90" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Part 2 of the roundabout line: independent oversight is delegated to IVOs (candidate: Fathom), which could include an AI insurer (e.g., AIUC), with a dotted line hinting the chain continues.">
    <!-- Box: independent oversight -->
    <rect x="14" y="34" width="120" height="36" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
    <text x="74" y="50" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">independent</text>
    <text x="74" y="63" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">oversight</text>

    <!-- Static Segment 1: independent oversight -> IVOs -->
    <path d="M 134 52 C 164 34, 198 70, 226 53"
          fill="none" stroke="#111111" stroke-width="1.35" stroke-linecap="round" />
    <polygon points="227,53 220,50.5 221.5,56.5" fill="#111111" />
    <text x="182" y="79" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" font-style="italic" fill="#555555">delegated to</text>

    <!-- Waypoint 1: IVOs -->
    <circle cx="232" cy="52" r="3.5" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
    <text x="232" y="21" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#000000">IVOs</text>
    <text x="232" y="33" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9" fill="#555555">(candidate: Fathom)</text>

    <!-- Animated Segment 2: IVOs -> AI insurer -->
    <path class="squig-draw" data-delay="120" d="M 236 52 C 276 32, 346 74, 386 53"
          fill="none" stroke="#111111" stroke-width="1.35" stroke-linecap="round" />
    <polygon class="squig-fade" data-delay="820" points="387,53 380,50.5 381.5,56.5" fill="#111111" />
    <text class="squig-fade" data-delay="360" x="312" y="79" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" font-style="italic" fill="#555555">could include</text>

    <!-- Waypoint 2: AI insurer -->
    <g class="squig-fade" data-delay="760">
      <circle cx="392" cy="52" r="3.5" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
      <text x="392" y="21" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#000000">AI insurer</text>
      <text x="392" y="33" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9" fill="#555555">(e.g., AIUC)</text>
    </g>

    <!-- Faint continuation hint -->
    <path class="squig-fade" data-delay="960" d="M 398 52 C 424 52, 446 58, 460 72"
          fill="none" stroke="#999999" stroke-width="1.1" stroke-dasharray="2,3" stroke-linecap="round" />
  </svg>
</figure>

Recently, AIUC has suggested that frontier labs conduct the technical evaluations and pool their own capital in order to [mutually insure themselves](https://www.aiuc.com/mutual?s=x) through the creation of a mutual. "A mutual is an insurance company owned by its policy holders. In this case, the labs would be the policyholder." That's kind of a roundabout way to say that: **the labs would own the mutual that insures them**.

And as for the insuring event? ["[I]n the case of a catastrophe."](https://www.aiuc.com/mutual?s=x) Such a catastrophe would likely involve some kind of physical injury or property damage (à la the first iteration of SB 813) if not death. Insurance may not be able to grant the legal immunity granted by the bill's first iteration, but, under this proposal, it would offer a financial cushion against liability. AIUC and frontier labs argue that such a setup creates incentives for joint research by AI providers and labs to reduce risk, echoing calls from frontier lab CEOs for [antitrust waivers](https://darioamodei.com/post/we-must-pace-the-frontier) in order to coordinate on safety.

But… There's more. Remember that, as part of this proposal, the mutual is owned by the frontier labs. And… "[b]ecause the mutual pays in case of catastrophe, it would only offer insurance coverage to labs that meet some **minimum safety standard.** The mutual is financially motivated to **create standards** that actually move the needle on safety."

Minimum safety standard in order to get the carrot of insurance coverage? Are the labs going to be creating the standards against which IVOs are judged, if not becoming IVOs themselves? And, even if frontier labs themselves may not actually become IVOs, they may be positioned to set the standards IVOs will be evaluated against.

**Through setting and informing standards, frontier labs may not only be getting keys to mutual coverage and some semblance of immunity: they may also be positioning themselves to set the (technical) terms for how others might too.**

<figure class="post-figure squig-stage" data-stage="3">
  <svg viewBox="0 0 560 206" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="The completed squiggly roundabout line: independent oversight is delegated to IVOs (candidate: Fathom), which could include an AI insurer (e.g., AIUC), proposed as a mutual (setting safety standards), owned by frontier AI labs—looping frontier AI labs directly beneath independent oversight.">
    <!-- Top box: independent oversight -->
    <rect x="14" y="34" width="120" height="36" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
    <text x="74" y="50" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">independent</text>
    <text x="74" y="63" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">oversight</text>

    <!-- Static top segments (already established) -->
    <path d="M 134 52 C 164 34, 198 70, 226 53"
          fill="none" stroke="#111111" stroke-width="1.35" stroke-linecap="round" />
    <polygon points="227,53 220,50.5 221.5,56.5" fill="#111111" />
    <text x="182" y="79" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" font-style="italic" fill="#555555">delegated to</text>

    <circle cx="232" cy="52" r="3.5" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
    <text x="232" y="21" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#000000">IVOs</text>
    <text x="232" y="33" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9" fill="#555555">(candidate: Fathom)</text>

    <path d="M 236 52 C 276 32, 346 74, 386 53"
          fill="none" stroke="#111111" stroke-width="1.35" stroke-linecap="round" />
    <polygon points="387,53 380,50.5 381.5,56.5" fill="#111111" />
    <text x="312" y="79" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" font-style="italic" fill="#555555">could include</text>

    <circle cx="392" cy="52" r="3.5" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
    <text x="392" y="21" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#000000">AI insurer</text>
    <text x="392" y="33" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9" fill="#555555">(e.g., AIUC)</text>

    <!-- Animated Segment 3: AI insurer -> a mutual -->
    <path class="squig-draw squig-draw-long" data-delay="120" d="M 396 52 C 444 52, 492 64, 492 103 C 492 144, 412 154, 332 154"
          fill="none" stroke="#111111" stroke-width="1.35" stroke-linecap="round" />
    <polygon class="squig-fade" data-delay="1020" points="330,154 337,151 337,157" fill="#111111" />
    <text class="squig-fade" data-delay="480" x="454" y="106" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" font-style="italic" fill="#555555">proposed as</text>

    <!-- Waypoint 3: a mutual -->
    <g class="squig-fade" data-delay="960">
      <circle cx="326" cy="154" r="3.5" fill="#ffe6ef" stroke="#111111" stroke-width="1.3" />
      <text x="326" y="177" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="10.5" font-weight="bold" fill="#000000">a mutual</text>
      <text x="326" y="190" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" fill="#555555">(sets safety standards)</text>
    </g>

    <!-- Animated Segment 4: a mutual -> frontier AI labs -->
    <path class="squig-draw" data-delay="1180" d="M 322 154 C 260 176, 180 132, 136 153"
          fill="none" stroke="#111111" stroke-width="1.35" stroke-linecap="round" />
    <polygon class="squig-fade" data-delay="1900" points="135,153 142,149.5 141.5,155.5" fill="#111111" />
    <text class="squig-fade" data-delay="1450" x="226" y="136" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="9.5" font-style="italic" fill="#555555">owned by</text>

    <!-- Bottom box: frontier AI labs -->
    <g class="squig-fade" data-delay="1860">
      <rect x="14" y="136" width="120" height="36" fill="#ffe6ef" stroke="#111111" stroke-width="1.5" />
      <text x="74" y="158" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11" font-weight="bold" fill="#000000">frontier AI labs</text>
    </g>

    <!-- Dotted =? connector between independent oversight and frontier AI labs -->
    <g class="squig-fade" data-delay="2150">
      <line x1="74" y1="74" x2="74" y2="132" stroke="#666666" stroke-width="1.1" stroke-dasharray="2,3" />
      <rect x="58" y="94" width="32" height="17" fill="#ffe6ef" />
      <text x="74" y="106" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="11.5" font-weight="bold" fill="#444444">= ?</text>
    </g>
  </svg>
</figure>

## conclusion

<figure class="post-figure">
  <img src="/assets/mcnerney-quote.png" alt="CalMatters Digital Democracy transcript excerpt of Jerry McNerney (00:25:09): 'There have been concerns raised that this approach will allow industry to certify itself. That will not be allowed by this bill as a part of the Committee amendments. The bill now directs the Attorney General to set regulations for how MROs operate and create strong conflict of interest protections.'" style="width: 100%; max-width: 620px; border: 1px solid #d8c2cb; border-radius: 3px; display: block; margin: 0 auto;" />
</figure>

All the way back in April 2025, SB 813's author, Senator Jerry McNerney, had already responded to concerns that the approach "will allow industry to certify itself" by promising that this ["will not be allowed by this bill."](https://calmatters.digitaldemocracy.org/hearings/h-11568)

We do not dispute that legislation like SB 813 can, in the end, support meaningful AI oversight. What we do aim to highlight is that: while there is not once that the bill mentions insurance, an emerging AI insurance industry may nonetheless be operating outside of the bill's legislative text—sketching a line connecting mechanisms for independent oversight back to AI labs themselves.

A key premise for delegating oversight to external actors is information asymmetry, especially technical information asymmetry. Technical expertise and properties of AI models are indeed important and perhaps ever more so. But what do we risk losing under a paradigm of AI governance focused on technical expertise and model properties alone?

There is hardly a dearth of information that public actors have, or of oversight they can exercise regarding societal AI risks that may not require special technical access: such as risks related to market power and concentration, or risks that come from public information.

By constraining our field of oversight to the technical, we risk losing sight not only of the forms of oversight that public actors are well-positioned to exercise, but also accountability for harms that arise from a more kaleidoscopic set: organizational norms, human error, and the social [contexts](https://arxiv.org/abs/2611.10168) in which models are deployed—perhaps a set for which we already have the legal tools and markets to address.

## stay tuned…

In our next blogpost in this series, we dig deeper into frontier labs' calls for an antitrust waiver. Does this make insurance an attractive mechanism? And is an antitrust exemption really in the works?

<script>
(function () {
  var stages = document.querySelectorAll('.squig-stage');
  if (!stages.length) return;

  var reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (reduceMotion || !('IntersectionObserver' in window)) return;

  stages.forEach(function (fig) {
    fig.querySelectorAll('.squig-draw').forEach(function (path) {
      var len = path.getTotalLength();
      path.style.strokeDasharray = len;
      path.style.strokeDashoffset = len;
    });
    fig.querySelectorAll('.squig-fade').forEach(function (el) {
      el.style.opacity = '0';
    });
  });

  function playStage(fig) {
    fig.querySelectorAll('.squig-draw').forEach(function (path) {
      var delay = parseInt(path.getAttribute('data-delay') || '0', 10);
      setTimeout(function () {
        path.style.strokeDashoffset = '0';
      }, delay);
    });
    fig.querySelectorAll('.squig-fade').forEach(function (el) {
      var delay = parseInt(el.getAttribute('data-delay') || '0', 10);
      setTimeout(function () {
        el.style.opacity = '1';
      }, delay);
    });
  }

  var observer = new IntersectionObserver(function (entries) {
    entries.forEach(function (entry) {
      if (entry.isIntersecting) {
        playStage(entry.target);
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.2 });

  stages.forEach(function (fig) { observer.observe(fig); });

  var timeline = document.querySelector('.margin-timeline');
  var connSvg = timeline ? timeline.querySelector('.timeline-connectors') : null;
  var cards = timeline ? Array.prototype.slice.call(timeline.querySelectorAll('.margin-card')) : [];
  var connectors = [];

  function layoutConnectors() {
    if (!timeline || !connSvg || cards.length < 2) return;
    while (connSvg.firstChild) connSvg.removeChild(connSvg.firstChild);
    connectors = [];

    var tlRect = timeline.getBoundingClientRect();
    var ns = 'http://www.w3.org/2000/svg';

    for (var i = 0; i < cards.length - 1; i++) {
      var r1 = cards[i].getBoundingClientRect();
      var r2 = cards[i + 1].getBoundingClientRect();
      var x = (r1.left - tlRect.left) + 26;
      var y1 = (r1.bottom - tlRect.top) + 8;
      var y2 = (r2.top - tlRect.top) - 8;
      if (y2 <= y1 + 14) continue;

      var lineLen = Math.max(1, (y2 - 5) - y1);
      var line = document.createElementNS(ns, 'line');
      line.setAttribute('x1', x);
      line.setAttribute('y1', y1);
      line.setAttribute('x2', x);
      line.setAttribute('y2', y2 - 5);
      line.setAttribute('stroke', '#888888');
      line.setAttribute('stroke-width', '1.2');
      line.style.strokeDasharray = lineLen;
      line.style.strokeDashoffset = lineLen;

      var arrow = document.createElementNS(ns, 'polygon');
      arrow.setAttribute('points', x + ',' + y2 + ' ' + (x - 3.5) + ',' + (y2 - 6.5) + ' ' + (x + 3.5) + ',' + (y2 - 6.5));
      arrow.setAttribute('fill', '#888888');
      arrow.style.opacity = '0';

      var label = document.createElementNS(ns, 'text');
      label.setAttribute('x', x + 9);
      label.setAttribute('y', (y1 + y2) / 2 + 3);
      label.setAttribute('font-family', 'Arial, Helvetica, sans-serif');
      label.setAttribute('font-size', '10');
      label.setAttribute('font-style', 'italic');
      label.setAttribute('fill', '#666666');
      label.textContent = 'fell to';
      label.style.opacity = '0';

      connSvg.appendChild(line);
      connSvg.appendChild(arrow);
      connSvg.appendChild(label);
      connectors.push({ y1: y1, y2: y2, len: lineLen, line: line, arrow: arrow, label: label });
    }
    updateConnectors();
  }

  function updateConnectors() {
    if (!timeline || !connectors.length) return;
    var tlTop = timeline.getBoundingClientRect().top;
    var triggerY = window.innerHeight * 0.72;

    connectors.forEach(function (c) {
      var startVP = tlTop + c.y1;
      var endVP = tlTop + c.y2;
      var p = reduceMotion ? 1 : Math.max(0, Math.min(1, (triggerY - startVP) / Math.max(1, endVP - startVP)));
      c.line.style.strokeDashoffset = c.len * (1 - p);
      c.label.style.opacity = Math.max(0, Math.min(1, (p - 0.18) / 0.32));
      c.arrow.style.opacity = Math.max(0, Math.min(1, (p - 0.88) / 0.12));
    });
  }

  var ticking = false;
  function onScroll() {
    if (!ticking) {
      window.requestAnimationFrame(function () {
        updateConnectors();
        ticking = false;
      });
      ticking = true;
    }
  }

  if (timeline) {
    layoutConnectors();
    window.addEventListener('scroll', onScroll, { passive: true });
    window.addEventListener('resize', layoutConnectors);
    window.addEventListener('load', layoutConnectors);
    if ('ResizeObserver' in window) {
      new ResizeObserver(layoutConnectors).observe(timeline);
    }
  }
})();
</script>
