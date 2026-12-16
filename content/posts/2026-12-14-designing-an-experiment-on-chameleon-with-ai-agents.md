---
abstract: <p>Chameleon gives you bare metal nodes you reserve and configure yourself,
  at the cost of more setup. An AI agent can now do that setup for you. Here is how
  to make sure it runs the experiment you meant.</p>
authors:
- Paul Marshall
categories:
- Tips and Tricks
- Featured
date: '2026-12-14'
featured: true
forum_link: https://forum.chameleoncloud.org/t/discussion-designing-an-experiment-on-chameleon-with-ai-agents/323
hide_image: false
image: 'https://chameleoncloud.org/media/filer_public/fd/a4/fda43b38-cfc0-4216-b070-276d80590578/designing-an-experiment-with-ai-agents.png'
related_posts:
- slug: one-place-to-plan-an-experiment-bare-metal-vms-and-availability
  title: "One Place to Plan an Experiment: Bare Metal, VMs, and Availability"
- slug: bare-metal-or-kvm-which-should-you-choose-and-when
  title: "Bare Metal or KVM: Which Should You Choose and When?"
slug: designing-an-experiment-on-chameleon-with-ai-agents
title: Designing an Experiment on Chameleon with AI Agents
---

If you run experiments on clusters, you're probably used to writing a job script and letting a scheduler find the hardware. That works when any free node will do. In many systems experiments, though, the hardware is part of what you're measuring. You need to know exactly which nodes you have, how they're connected, and that nothing else is running on them. Chameleon gives you that control with bare metal nodes you reserve and configure yourself. The cost is more setup. You find nodes that fit, check when they're free, reserve them, and build the software environment before you can measure anything. An AI agent can now do that setup for you.

Say you've written a new allreduce algorithm and want to show it beats the MPI library's default as the cluster grows. On a shared cluster, the scheduler might place your job on nodes of different generations, on different switches, next to other users' jobs. Each of those changes the numbers. On Chameleon, you can ask for exactly the hardware you want:

<blockquote style="border-left: 4px solid #ccc; padding-left: 1em; margin-left: 0;">
<p>Set up a 16-node MPI cluster on identical bare metal nodes at one site. Compare the allreduce in this repository with the MPI library's default at 2, 4, 8, and 16 nodes, using a standard MPI benchmark.</p>
</blockquote>

The agent queries Chameleon's hardware catalog for a node type with sixteen free nodes, reserves them, boots an image, installs MPI, and sets up the hosts to reach each other. Doing that by hand can take hours.

Or say you've written a faster attention kernel for LLM inference. Its speedup comes from how it uses GPU memory, and memory bandwidth and on-chip memory size differ from one GPU generation to the next. A speedup measured on the one GPU in your lab may be larger or smaller on another, and some kernels don't run on older GPUs at all. Chameleon has several generations of GPUs across its sites, available on bare metal. You could ask:

<blockquote style="border-left: 4px solid #ccc; padding-left: 1em; margin-left: 0;">
<p>Benchmark the attention kernel in this repository against PyTorch's built-in attention on every GPU generation available on Chameleon. Use the same inputs on each, and report the speedup on each GPU.</p>
</blockquote>

The agent finds each GPU node type in Chameleon's hardware catalog, works out when each is free, and reserves them in turn. It builds the same software environment on each node, so the GPU is the only thing that changes between runs. Because the nodes are bare metal, the numbers measure the GPU itself, with no virtualization layer in between.

You can do this today with Claude Code, Codex, or a similar coding agent.

Whether the agent runs the experiment you meant depends on what you tell it at the start, and on checking what it measured. The practices below are what we recommend for any experiment design on Chameleon, whichever agent you use.

## Experiment Design Guidance

When a question is left open, AI agents usually pick a default that looks reasonable and carry on without asking ([Vijayvargiya et al., 2026](https://arxiv.org/abs/2502.13069)). The result can be an experiment that looks correct but doesn’t test what you meant it to. A few general principles can help guide the agent:

* **Write your hypothesis and how you expect to test it.** Instruct the agent on what metrics you will use and how it should measure them (e.g. using specific software tools such as a specific network measurement stack vs. another, etc.).
* **Answer open questions yourself.** For example, state assumptions about using all nodes of the same type or different types (and what can differ about them if they can differ: NICs, CPU generation, etc). Or if running a networking experiment, tell the agent whether you are going to be measuring things like latency or throughput and whether nodes should be on the same switch or distributed (between multiple sites?). The agent will not likely ask and those assumptions can matter significantly to the questions your experiment is meant to answer.

## Deploy Experiments, Measure Results, and Basic Verification

Many of these recommendations are common for any systems experiment. Often these items are things a researcher may intuitively know but not think to explicitly write for an agent. The point here is that agents need these explicit instructions to make sure they are followed for your specific experiment design instead of relying on what an agent happens to recall for how it should set up and run such an experiment (which may or may not be what you want). These rules can be provided via the agent instructions file (e.g. `CLAUDE.md`). Others (like sanity-checks or using different agents) are up to you to do as part of your process.

* **Have the agent survey the available resources first (read-only).** Ask the agent to gather node types, counts, inventory data about the hardware, availability of those node types, and any supported images for the hardware.
* **Ask the agent to create a plan with specific hardware for your experiment so that it can be reviewed.** Make sure the hardware the agent selects for your experiment will suffice for the questions you are trying to answer. For example, if your research is determining how fast training can be done across multiple GPUs and you don’t clarify whether or not you want those GPUs in the same box or across a specific network, the agent might pick reasonable GPU nodes with a single GPU when what you wanted was 1 node with multiple GPUs. These kinds of assumptions can’t be left to the agent to “just pick” on its own. If the particular agent you are using (e.g. Claude) supports plan mode, this can be a good place to use it. Ask for the plan in phases, such as setup, run, and analysis, with a check after each one.
* **Sanity-check against what the hardware can do.** Work out the theoretical limits of the hardware you are evaluating so you can quickly compare what the agent produces to what is even possible. This can be a quick way to make sure the agent is at least in the ballpark as you iterate and not out in left field with its experiment design, making outrageous claims that mean nothing to an agent but are obviously wrong to practitioners who understand the underlying limitations.
* **Measure with a trusted tool and workload.** Instruct the agent to use common/accepted tools where possible (e.g. common network measurement tools like iperf) instead of writing its own tools or cobbling together its own measurement technique. A widely used benchmark is something that can be trusted whereas ad-hoc measurements from AI agents are not (yet anyway).
* **Plan for noise.** A single experiment run can be off by a significant amount due to warm-up, caching, or background activity. Instruct the agent to do warm-up runs, repeated analysis runs (e.g. 3 warm-up, and 10 timed runs), reporting the statistics you need across those runs. Also instruct the agent any specifics needed to control for noise, such as pinning runs to a specific CPU socket.
* **Record the hardware used.** Instruct the agent to save specifics for which hardware it uses in an experiment and the current state of the resource (possibly NIC serial numbers, etc. if those are relevant to your experiment) as well as specific software versions (which OS, kernel version, etc that may be relevant). This way repeated runs can be compared against the designed experiment in a trusted manner. On Chameleon, have the agent save at least each node's entry from the [resource discovery API](https://api.chameleoncloud.org/docs) with every result, including its version field. Each entry records details down to the BIOS version, the NIC model and driver, each drive's model, firmware revision and serial number, and the node's rack position. You can also have the agent check these details on the node itself and save any differences it finds. They should match, but the record then shows the hardware you actually ran on. A later run can compare the two entries to see whether anything about the hardware changed.
* **Have the agent record every command in a log.** Agents won’t log everything they do by default and creating a log of every command the agent runs is a relatively inexpensive way to audit a run after the fact for actions the agent took. Some agents may have a configuration setting to enable logging for all commands that you can enable.
* **Have a different agent (or person) check the results.** The agent that runs the experiment tends to confirm its own results ([Xu et al., 2024](https://arxiv.org/abs/2402.11436); [Panickssery et al., 2024](https://arxiv.org/abs/2404.13076)) so a separate agent will be less influenced by all the work that went into the setup as confirmation that the results hold up under scrutiny.

To try this yourself, install our [Chameleon skills](https://cloudconversations.org/skills/) for Claude Code or Codex. If you don't have a coding agent, we'll offer a hosted agent for Chameleon in the new year. To hear when it's ready, join the mailing list at [cloudconversations.org](https://cloudconversations.org).

We've started a [discussion on the Chameleon forum](https://forum.chameleoncloud.org/t/discussion-designing-an-experiment-on-chameleon-with-ai-agents/323) about designing experiments with AI agents. Join in with your own practices, the prompts that worked for you, and the places an agent went wrong.
