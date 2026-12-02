---
title: "May contain traces of AI"
date: '2026-12-01T22:00:00+01:00'
author: Anne
layout: post
published: false
lang: en
permalink: /en/2026/12/01/may-contain-traces-of-ai/
translation: /2026/12/01/kan-sporen-van-ai-bevatten.html
tags:
  - '2026'
  - 'ai'
---

At iBestuur's AI & Overheid conference on November 12, the Dutch Data Protection Authority (Autoriteit Persoonsgegevens, AP) said something striking about code. Software written largely with AI tools such as Claude Code "can itself count as an AI system", [iBestuur reports](https://ibestuur.nl/data-en-ai/toepassingen/ap-meer-systemen-vallen-onder-de-ai-verordening) about the presentation (in Dutch; the translations here are mine). Even if it is just a web form. If your IT department leans on such tools, then according to the AP almost everything it produces quickly becomes AI.

My first reaction was that this is a category error. A highway built with an asphalt paver is not a vehicle, and the A2 does not need an annual vehicle inspection. But I don't get off that easily. [Arnoud Engelfriet](https://lnkd.in/p/eQWnxSE3), tech lawyer at ICTRecht, finds the conclusion against the spirit of the AI Act and added: "cannot find legal reasoning". So here is an attempt by a non-lawyer. I'll start where I think the confusion starts.

## Where the confusion starts

Training is looking for a pattern in data. What comes out is called a model: a decision tree with thresholds, for example, or a language model. Output is what the model produces when you then use it: input goes in and a decision comes out, or a text, or a piece of code.

<figure class="mo-fig">
<style>
.mo-fig{margin:1.5rem 0}
.mo-fig svg{display:block;width:100%;height:auto;background:var(--code-bg);border:1px solid var(--border-color)}
.mo-t,.mo-m{font-family:inherit;dominant-baseline:central}
.mo-t{fill:var(--text-color);font-size:14px}
.mo-m{fill:var(--text-muted);font-size:12px}
.mo-a{fill:var(--accent-color)}
.mo-l{fill:none;stroke:var(--border-strong);stroke-width:1}
.mo-b{fill:none;stroke:var(--border-strong);stroke-width:1}
.mo-ba{fill:none;stroke:var(--accent-color);stroke-width:1}
.mo-bd{fill:none;stroke:var(--border-strong);stroke-width:1;stroke-dasharray:4 3}
.mo-h{fill:var(--text-muted)}
.mo-p{fill:none;stroke:var(--text-muted);stroke-width:1}
.mo-s{font-size:13px}
</style>
<svg viewBox="0 0 760 334" role="img" aria-label="Two rows. Top: data goes through the step train and becomes a decision tree; the step use turns that decision tree and a new case as input into a decision. Bottom: data goes through the step train and becomes a language model; the step use turns that language model and a prompt as input into code. The model in use is the AI system. The decision and the code are output and not an AI system.">
<defs><marker id="mo-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="mo-h" d="M0 0L10 5L0 10z"/></marker></defs>
<text class="mo-m" x="325" y="22" text-anchor="middle">model</text>
<text class="mo-m" x="660" y="22" text-anchor="middle">output</text>
<rect class="mo-b" x="20" y="102" width="70" height="36"/><text class="mo-t" x="55" y="120" text-anchor="middle">data</text>
<line class="mo-l" x1="90" y1="120" x2="127" y2="120" marker-end="url(#mo-arr)"/>
<rect class="mo-p" x="130" y="104" width="90" height="32" rx="16"/><text class="mo-m mo-s" x="175" y="120" text-anchor="middle">train</text>
<line class="mo-l" x1="220" y1="120" x2="257" y2="120" marker-end="url(#mo-arr)"/>
<rect class="mo-ba" x="260" y="102" width="130" height="36"/><text class="mo-t" x="325" y="120" text-anchor="middle">decision tree</text>
<line class="mo-l" x1="390" y1="120" x2="427" y2="120" marker-end="url(#mo-arr)"/>
<rect class="mo-p" x="430" y="104" width="110" height="32" rx="16"/><text class="mo-m mo-s" x="485" y="120" text-anchor="middle">use</text>
<line class="mo-l" x1="540" y1="120" x2="577" y2="120" marker-end="url(#mo-arr)"/>
<rect class="mo-bd" x="580" y="102" width="160" height="36"/><text class="mo-t" x="660" y="120" text-anchor="middle">decision</text>
<rect class="mo-b" x="385" y="42" width="200" height="30"/><text class="mo-t" x="485" y="57" text-anchor="middle">input: a new case</text>
<line class="mo-l" x1="485" y1="72" x2="485" y2="101" marker-end="url(#mo-arr)"/>
<rect class="mo-b" x="20" y="232" width="70" height="36"/><text class="mo-t" x="55" y="250" text-anchor="middle">data</text>
<line class="mo-l" x1="90" y1="250" x2="127" y2="250" marker-end="url(#mo-arr)"/>
<rect class="mo-p" x="130" y="234" width="90" height="32" rx="16"/><text class="mo-m mo-s" x="175" y="250" text-anchor="middle">train</text>
<line class="mo-l" x1="220" y1="250" x2="257" y2="250" marker-end="url(#mo-arr)"/>
<rect class="mo-ba" x="260" y="232" width="130" height="36"/><text class="mo-t" x="325" y="250" text-anchor="middle">language model</text>
<line class="mo-l" x1="390" y1="250" x2="427" y2="250" marker-end="url(#mo-arr)"/>
<rect class="mo-p" x="430" y="234" width="110" height="32" rx="16"/><text class="mo-m mo-s" x="485" y="250" text-anchor="middle">use</text>
<line class="mo-l" x1="540" y1="250" x2="577" y2="250" marker-end="url(#mo-arr)"/>
<rect class="mo-bd" x="580" y="232" width="160" height="36"/><text class="mo-t" x="660" y="250" text-anchor="middle">code</text>
<rect class="mo-b" x="385" y="172" width="200" height="30"/><text class="mo-t" x="485" y="187" text-anchor="middle">input: a prompt</text>
<line class="mo-l" x1="485" y1="202" x2="485" y2="231" marker-end="url(#mo-arr)"/>
<path class="mo-ba" d="M260 282v7H540v-7"/>
<text class="mo-t mo-a" x="400" y="310" text-anchor="middle">AI system: a model in use</text>
<path class="mo-bd" d="M580 282v7H740v-7"/>
<text class="mo-t" x="660" y="310" text-anchor="middle" style="fill:var(--text-muted)">not an AI system</text>
</svg>
</figure>

So there are two steps. Engineers call only the second step inference. Recital 12 of the AI Act counts both as the "capability to infer": obtaining outputs, and deriving models or algorithms from data. That is where the confusion starts.

## What the AI Act says

According to Article 3 of the [AI Act](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202401689), an AI system is a system that "infers, from the input it receives, how to generate outputs such as predictions, content, recommendations, or decisions". That is a model in use: input goes in and the system infers what should come out. So output is in the definition itself, as something an AI system makes. It does not say that what comes out is an AI system too.

Recital 12 says the definition should distinguish AI from simpler traditional software, and should not cover systems based on "rules defined solely by natural persons". So that exception is worded in terms of who defined the rules, not in terms of what the system does. That comes back to bite later.

## The decision tree

The AP's example is a decision tree trained on historical data. In production that is a list of if-statements that no longer learns anything. Still it falls under the AI Act, says the AP.

That is right. The tree is a model, the middle of the top row. Deploy it and you have a model in use: a new case goes in and a decision comes out. That it no longer learns does not matter. According to the definition an AI system "may" exhibit adaptiveness; it does not have to.

## Output is not a model

Then the step to code. According to the AP, a system "developed with the help of data inference" qualifies as an AI system. In that reading, code from an AI tool was developed that way, so the product is an AI system too.

That is where it goes wrong. The AP sees that something was inferred while the code was being made and treats that as the first step, training. It was the second step, use. The language model had already been trained. It got a prompt and gave output.

Look at the two rows. The code is on the right, in the same place as the decision of a decision tree. Nobody calls that decision an AI system. A letter from a chatbot isn't one either, and neither is a generated image. In the definition, code falls under content: something an AI system generates.

But code runs, and a letter doesn't. True, and then that code has to meet the definition itself. Is it a model in use? A web form is not. It executes what is written. Who or what typed the code changes nothing about that.

## The exception turned around

According to iBestuur the AP added: "Only rules drawn up entirely by humans fall outside it." That turns recital 12 around. The recital says that systems with human-defined rules are not AI systems. It does not say that everything else is. Whatever falls outside an exception still has to meet the definition itself.

And to complete the confusion: linear and logistic regression. Those are models, and according to the AP they fall under the AI Act "in principle" as well. The [European Commission's guidelines](https://ai-act-service-desk.ec.europa.eu/sites/default/files/2025-08/commission_guidelines_on_the_definition_of_an_artificial_intelligence_system_established_by_regulation_eu_20241689_ai_actenglish_nf2skcqfrtjdfggjavcodopcwz4_112455.PDF) list them as an example of what falls outside it.

## Two decision trees

Since it started with a decision tree, here are two.

<figure class="mo-fig">
<svg viewBox="0 0 760 322" role="img" aria-label="Decision tree according to the AP. Was it developed with the help of data inference? Yes: AI system. No: were all rules drawn up entirely by humans? No: AI system. Yes: are you sure? Yes: not an AI system. No: AI system.">
<text class="mo-m" x="20" y="28">According to the AP</text>
<text class="mo-t" x="20" y="70">Was it developed with the help of data inference?</text>
<path class="mo-l" d="M30 84V138"/>
<path class="mo-l" d="M30 104H52"/><text class="mo-m" x="58" y="104">yes</text>
<path class="mo-l" d="M30 138H52"/><text class="mo-m" x="58" y="138">no</text>
<rect class="mo-ba" x="100" y="92" width="104" height="24" rx="3"/><text class="mo-t mo-a" x="152" y="104" text-anchor="middle">AI system</text>
<text class="mo-t" x="100" y="138">Were all rules drawn up entirely by humans?</text>
<path class="mo-l" d="M110 152V298"/>
<path class="mo-l" d="M110 172H132"/><text class="mo-m" x="138" y="172">yes</text>
<path class="mo-l" d="M110 298H132"/><text class="mo-m" x="138" y="298">no</text>
<text class="mo-t" x="180" y="172">Are you sure?</text>
<text class="mo-m" x="180" y="194">(autocomplete, Stack Overflow, the colleague who asks ChatGPT everything)</text>
<path class="mo-l" d="M190 208V264"/>
<path class="mo-l" d="M190 230H212"/><text class="mo-m" x="218" y="230">yes</text>
<path class="mo-l" d="M190 264H212"/><text class="mo-m" x="218" y="264">no</text>
<rect class="mo-b" x="260" y="218" width="156" height="24" rx="3"/><text class="mo-t" x="338" y="230" text-anchor="middle">not an AI system</text>
<rect class="mo-ba" x="260" y="252" width="104" height="24" rx="3"/><text class="mo-t mo-a" x="312" y="264" text-anchor="middle">AI system</text>
<rect class="mo-ba" x="180" y="286" width="104" height="24" rx="3"/><text class="mo-t mo-a" x="232" y="298" text-anchor="middle">AI system</text>
</svg>
</figure>

<figure class="mo-fig">
<svg viewBox="0 0 760 258" role="img" aria-label="Decision tree according to me. Was it developed with the help of data inference? No: not an AI system, test it anyway. Yes: are you deploying the model, or the output of that model? The model: AI system, unless it is regression, in which case not according to the Commission but according to the AP. The output: not an AI system, unless a model runs inside it again.">
<text class="mo-m" x="20" y="28">According to me</text>
<text class="mo-t" x="20" y="70">Was it developed with the help of data inference?</text>
<path class="mo-l" d="M30 84V230"/>
<path class="mo-l" d="M30 104H52"/><text class="mo-m" x="58" y="104">yes</text>
<path class="mo-l" d="M30 230H52"/><text class="mo-m" x="58" y="230">no</text>
<text class="mo-t" x="100" y="104">Are you deploying the model, or the output of that model?</text>
<path class="mo-l" d="M110 118V186"/>
<path class="mo-l" d="M110 142H132"/><text class="mo-m" x="138" y="142">model</text>
<path class="mo-l" d="M110 186H132"/><text class="mo-m" x="138" y="186">output</text>
<rect class="mo-ba" x="196" y="130" width="104" height="24" rx="3"/><text class="mo-t mo-a" x="248" y="142" text-anchor="middle">AI system</text>
<text class="mo-m" x="314" y="135">unless it is regression: not according to</text>
<text class="mo-m" x="314" y="151">the Commission, but according to the AP</text>
<rect class="mo-b" x="196" y="174" width="156" height="24" rx="3"/><text class="mo-t" x="274" y="186" text-anchor="middle">not an AI system</text>
<text class="mo-m" x="366" y="186">unless a model runs inside it again</text>
<rect class="mo-b" x="100" y="218" width="156" height="24" rx="3"/><text class="mo-t" x="178" y="230" text-anchor="middle">not an AI system</text>
<text class="mo-m" x="270" y="230">test it anyway</text>
</svg>
</figure>

These decision trees were not trained on data. They were typed out by a language model, so according to the first tree this blog is now an AI system.

## The same form

The AP gives an example itself: a form that helps determine which patients are admitted or how long they have to wait. Built with AI tools, that would be high-risk. If a colleague types the same code by hand, it is ordinary software in that reading. The form does exactly the same thing in both cases, and the patient does not notice the difference. It works the other way around too: a decision tree you train with pen and paper and then put into code is still a model.

I share the concern behind it. The AP says that precisely in this kind of application errors creep in easily, at people's expense. That is true, and tests and review help against it. It is also true for the form someone puts together by hand on a Friday afternoon.

## Conclusion

An AI system is a model in use: input goes in and the model infers what the output should be. A decision tree that assesses cases is one. An AI tool that writes code is one too. The code that comes out is output. It only becomes an AI system itself if a model runs inside it again, and no model runs inside a web form.

The AP is right about the decision tree and takes that line one step too far. Whether something is an AI system depends on what the software does, not on who or what wrote it.

From December 2027 the obligations for high-risk AI apply. It would help if by then it is settled that they are about models, and not about everything a model once typed out.
