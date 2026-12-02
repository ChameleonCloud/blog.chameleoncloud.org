---
abstract: '
It is a busy month as we prepare for the end of the year, and many upcoming changes in the New Year.
This month, two-week leases are back for Chameleon for Christmas, and we have a proposal for new allocation
and lease rules that we''d like your feedback on. We also have 20 new user artifacts on Trovi, including 15
reproductions of recent systems papers from a UChicago course. The changelog brings bare metal Trovi artifacts,
CLI auth updates, and new CentOS 10 Stream and Ubuntu 26.04 CUDA images, along with load balancers at CHI@TACC.
With so many upcoming changes, we included a recap at the end of the blog.
'
authors: []
categories:
- Chameleon Changelog
- Featured
date: '2026-12-01'
featured: true
hide_image: false
image: 'https://chameleoncloud.org/media/filer_public/0b/16/0b1699b9-35c8-44a7-8b45-1a6f35d764e7/juan-carlos-fernandez-rodriguez-lidrieeo4d0-unsplash.jpg'
related_posts:
- slug: chameleon-newsletter-changelog-october-2026
  title: Chameleon Newsletter & Changelog October 2026
- slug: chameleon-newsletter-changelog-september-2026
  title: Chameleon Newsletter & Changelog September 2026
- slug: chameleon-newsletter-changelog-august-2026
  title: Chameleon Newsletter & Changelog August 2026
slug: chameleon-newsletter-changelog-november-2026
subtitle: 'Welcome to the Chameleon November 2026 Newsletter!'
title: 'Chameleon Newsletter & Changelog November 2026'
---

It is a busy month as we prepare for the end of the year, and many upcoming changes in the New Year.
This month, two-week leases are back for Chameleon for Christmas, and we have a proposal for new allocation
and lease rules that we'd like your feedback on. We also have 20 new user artifacts on Trovi, including 15
reproductions of recent systems papers from a UChicago course. The changelog brings bare metal Trovi artifacts,
CLI auth updates, and new CentOS 10 Stream and Ubuntu 26.04 CUDA images, along with load balancers at CHI@TACC.
With so many upcoming changes, we included a recap at the end of the blog.

- [Chameleon for Christmas](#chameleon-for-christmas)
- [Proposal for New Allocations and Leases Rules](#proposal-for-new-allocations-and-leases-rules)
- [New on Trovi](#new-on-trovi)
- [Changelog](#changelog)
- [Out with the Old, In with the New](#out-with-the-old-in-with-the-new)
- [Holiday Support Schedule](#holiday-support-schedule)

## Chameleon for Christmas

As is now traditional, as our holiday gift to the research community, we will have a “Chameleon for Christmas” period this year when you can make extended 2-week leases as opposed to the usual 7 day lease. Yes, you read this right, we are talking 14 days of continuous use, even on the GPU resources!

The Extended Lease Window will start on Monday, December 21st 9 AM Central Time and continue through Wednesday 23rd 4PM Central Time. Anytime during this time window, you can make a 14 day lease starting at any time during this window.

Thank you for making this year another milestone for open, reproducible computer science experimentation—from bare metal and virtualized cloud runs to edge-to-cloud workflows and shared artifacts – we can hardly wait to see what the New Year will bring!

## Proposal for New Allocations and Leases Rules

Chameleon has been an increasingly popular resource – we are delighted to see that, and also delighted to see all the [impactful research](https://chameleoncloud.org/user/projects/chameleon-used-research/) and [exciting educational ventures](https://trovi.chameleoncloud.org/dashboard/artifacts?tags=education) produced by our users! At the same time, more interest means that it is harder than ever to find much needed resources. The situation got so bad that some users tell us that the maximum lease time of 7 days is *too long* for a lease – they can’t get any resources in a reasonable timeframe because everything is already reserved! It is also clear that not everybody has the same community minded approach to using a shared resource. In particular, we have seen some projects aggressively reserve resources far into the future and ask for an SU recharge before any actual work gets done (needless to say we are not able to accommodate such requests!). We are also seeing increased requests from projects that do not strictly speaking need the unique bare metal reconfiguration capabilities or hardware that Chameleon supports, and could be better served by resources administered under the [ACCESS project](https://access-ci.org/) that offers vastly superior capacity for domain science exploration.

Chameleon is a unique and relatively small platform which requires us to manage the resources we have carefully, so as to ensure that it remains accessible for projects that need it the most. For this reason, starting next year, we propose to adapt our allocation and lease policies to continue supporting as many researchers and projects as we can, foster better sharing dynamics, and ensure that Chameleon resources go to the projects that need them the most. We detail these proposals below and solicit your feedback on how these changes will affect you and your work. To provide such feedback – or to ask questions about reasoning behind or details of the proposed solution – please use the discussion thread [on our forum](https://forum.chameleoncloud.org/t/chameleon-usage-policy-revision/322).

The proposed changes are as follows:

- Allocation requests will be asked to specify whether the proposed research needs the unique capabilities of Chameleon (e.g., bare metal reconfiguration, edge capabilities, packaging experiments for Trovi, etc.) and if so why (1-2 sentences)
- There will be limits on total active SU allocation and burn rate expectation granted per PI depending on specific circumstances.
- We will be overall more strict in enforcing our policies, in particular requiring that the proposed research allocations are consistent with the mission of the project (i.e., support for computer science systems research), results are meant for publication at open conferences and journals, and requiring international scientists to work through their US collaborators ([as we already outlined in the March Newsletter](https://blog.chameleoncloud.org/posts/chameleon-newsletter-changelog-march-2026/)).
- Allocation requests will need to ask for specific resources and will be subsequently restricted to using only those resources
- Projects will be limited to at most 6,000 SUs in active leases and 3,000 SUs in future leases at any given time \[or alternatively 4 active GPU leases and 2 future GPU leases or 4 future node leases\] – with [non-stacking rule](https://chameleoncloud.org/learn/frequently-asked-questions/#toc-what-are-the-policies-on-chameleon-resource-usage-) remaining in effect.
- Exemptions: allocations for large classes and reproducibility initiatives will be awarded potentially more SUs and less strict limits on leases up front but will be asked to present a stricter motivation of their needs.

We expect that if your project is a good fit for Chameleon and you have been using the resource responsibly, you will barely notice any of these changes – or your access to resources and their availability will improve. These proposals are also in line with – or more generous – than usage limits enforced by platforms comparable to Chameleon. Again, [please let us know this month if these limits work for you](https://forum.chameleoncloud.org/t/chameleon-usage-policy-revision/322) – as I mentioned above some of you argued for lowering the 7 day lease limitation which we may have to do in the future if the measures above don’t work.

## New on Trovi

We have been particularly lucky this month to see many contributions from our users on Trovi – exactly 20 in all!

First, a special shoutout goes to **Devin Bayly from University of Arizona** who contributed an [image for the Ponte Vecchio nodes](https://trovi.chameleoncloud.org/dashboard/artifacts/c91f41dc-e852-4863-93d2-3ddb230ce6c9) (GPU_PONTEVECCHIO in [availability calendar](https://discover.chameleoncloud.org/)) – while you can of course start from scratch with those nodes using our CC-Ubuntu24.04 image, Devin’s image comes with Intel oneAPI 2026.1, Intel's GPU monitoring tools (xpu-smi, clinfo), a copy of llama.cpp already built for Intel GPUs, and the pi agent harness to get you up and running quickly – many thanks to Devin, this will make everybody’s experimentation easier!

Secondly, we have multiple contributions from two distinct sources. The first one is the CS330 course taught in University of Chicago during Fall 2026, building on the foundations of CS230 (Operating Systems) with an additional hands-on systems reproducibility component. Alongside their OS coursework, students select a leading systems paper and reproduce its main experiment using Chameleon, then package the workflow on Chameleon Trovi so others can run, learn, and advance research. The selected papers are coming from various conferences, such as OSDI, SOSP, ASPLOS, EuroSys, SIGCOMM, MLSys, NeurIPS, ICLR, ATC, FAST – what a great idea for a course that gives students experience with recent research! There are no fewer than 15 artifacts – 14 of which were contributed in November and 1 from October – you can browse through them [via this collection](https://trovi.chameleoncloud.org/dashboard/artifacts/98336347-217c-463f-8bb9-7330214da07f) and see if you can reproduce or extend those results – or integrate them in your teaching or other exploration. And when in doubt, you can use [the comment feature](https://chameleoncloud.readthedocs.io/en/latest/technical/experiments/browsing_artifacts.html#commenting-on-artifacts) to ask questions. Many thanks to all who contributed!

Reproducibility Ambassadors have also been hard at work packaging results from the recent conferences – in particular, you can now re-play on Chameleon and gain new insight into selected results from SIGMOD ’24 and '25, MLSys '25, as well as VLDB ’25 and ’26. Many thanks to **Aroma Hoque from UMass Boston, Sina Heidari from Virginia Tech, as well as Shubham Kaushik and Boao Chen from Brandeis University** for their contributions!

## Changelog

**Trovi artifacts without Jupyter.** When we first created [Trovi](https://chameleoncloud.readthedocs.io/en/latest/technical/experiments/packaging_artifacts.html) many years ago, there was an implicit assumption that artifacts were orchestrated via [Jupyter notebooks](https://chameleoncloud.readthedocs.io/en/latest/technical/jupyter/index.html#jupyter), since that was the most popular method of creating experiments programmatically at the time. But in practice users still use a variety of methods to create experiments so we are in the process of generalizing Trovi to support many methods of experiment deployment. This month, we’ve made it possible to take any GitHub repository and turn it into an artifact that runs on a single bare metal instance -- and [here is how](https://chameleoncloud.readthedocs.io/en/latest/technical/experiments/packaging_artifacts.html). A user who goes to run your artifact will click “Bare Metal Launch,” and confirm details of the launch. This action will create a lease, configure the desired instance, and download the artifact content to it. The user will then be able to access that instance via SSH and follow your instructions to run your experiment. For more information, [see our documentation](https://chameleoncloud.readthedocs.io/en/latest/technical/experiments/packaging_artifacts.html). We were curious how well it would work and to test that we tried it on [this artifact](https://trovi.chameleoncloud.org/dashboard/artifacts/af8ef3f2-5b92-47bb-acc9-46c2d44de17f) which comes from the paper “[PaCaR: Improved Buffered I/O Locality on NUMA Systems with Page Cache Replication](https://dl.acm.org/doi/10.1145/3767295.3769359),” that won the Best Paper award at Eurosys ‘26 – a very interesting result! You may have other results you are curious about… If you have any questions or feedback about bare metal artifacts, please reach out to us via the [help desk](https://chameleoncloud.org/user/help/).

**Updates to CLI authentication.** In the past, we have been lenient regarding CLI authentication on Chameleon, allowing you to either use a password, which has no two-factor authentication, or an OpenStack application credential, which functions like an API key. Recently, we created [`ccauth`](https://chameleoncloud.readthedocs.io/en/latest/technical/cli/ccauth.html) which improves CLI security by having you authenticate your CLI session from your browser. In January, we will be phasing out CLI passwords entirely, and placing limits on application credentials, requiring all application credentials to be both “restricted” and have an expiration date of 6 months. This month, we’ve made several improvements to `ccauth` before we roll out these new policies. First, you can install the `chameleon-ccauth` pypi package instead of building from git. We also improved the docs for `ccauth`, and we fixed an issue that prevented it from working if the site was undergoing maintenance. Additionally, we have removed `cc-login`, which created insecure application credentials. For alternatives, [see our documentation](https://chameleoncloud.readthedocs.io/en/latest/technical/cli/cc_login.html#cli-cc-login).

**New images: CentOS 10 Stream and Ubuntu 26 CUDA**. This month, we’ve published [two new images](https://chameleoncloud.readthedocs.io/en/latest/technical/images/index.html) to our bare metal sites. The first is CentOS 10 Stream. CentOS 9 Stream goes end of life at the end of May, so be sure to upgrade to 10 before then. Additionally, we now have a CUDA variant of Ubuntu 26.04. This is similar to our other CUDA images, it is built on the base Ubuntu 26.04 but comes with CUDA preinstalled. Be aware that [Ubuntu 26.04 only supports CUDA 13](https://chameleoncloud.readthedocs.io/en/latest/technical/images/supported_images.html), which doesn’t work with some of our older GPU nodes. If you are using our K80, M40, P100, or V100 nodes, you’ll need to stay on Ubuntu 24.04.

**Octavia Load Balancer on CHI@TACC.** The last resource on Chameleon that was [exclusive to KVM@TACC](https://blog.chameleoncloud.org/posts/mix-and-match-combining-bare-metal-and-virtualized-instances/) was the Octavia, the OpenStack load balancer as a service tool. This service allows you to use a single IP address to distribute connections between instances. This month, you can now use load balancers on CHI@TACC. For more information on using this service, [see our documentation](https://chameleoncloud.readthedocs.io/en/latest/technical/kvm/kvm_lbaas.html#load-balancer-as-a-service).

## Out with the Old, In with the New

A quick reminder that we have a lot of new changes planned that will take effect in the New Year – make sure to familiarize yourself with the new versions and ask questions to make the transition easier!

- [Resource discovery](https://blog.chameleoncloud.org/posts/chameleon-newsletter-changelog-june-2026/)
  - Out: the Old Resource Discovery that was difficult to browse, and where information about resources and their availability were in completely different parts of the system, and only had bare metal resources anyway (no VM instances! at all) – going away in January!
  - In: the New Resource Discovery which supports reasonable resource filters, has information about resources and their availability side by side, and now has VM instances
- [Interface to VM resources](https://blog.chameleoncloud.org/posts/chameleon-newsletter-changelog-august-2026/)
  - Out: KVM@TACCC that had no access to object store, FABRIC integration, or reservable IPs – going away on January 15!
  - In: Merged bare metal and VM resources that give you many wonderful [capabilities that used to be available only on bare metal – and allow you to mix and match bare metal and virtualized instances in one experiment](https://blog.chameleoncloud.org/posts/mix-and-match-combining-bare-metal-and-virtualized-instances/).
- [Changes to Chameleon Leases and Allocations](#proposal-for-new-allocations-and-leases-rules) as per above
  - Out: overly permissive policies – going away with new allocations starting January!
  - In: lease limitations to ensure fairer sharing among our users
- [Changes to authentication](#changelog)
  - Out: CLI passwords and unrestricted app credentials – going away in January!
  - In: ccauth and restricted app credentials with expiration dates

## Holiday Support Schedule

Our Help Desk will operate on a holiday schedule from Dec. 24 through Jan 3, meaning we won’t be monitoring tickets during this time.

Wishing you a restful holiday season, joyful celebrations, and bold new experiments in the New Year!
