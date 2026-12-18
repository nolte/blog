---
title: "When verification moves to CI, a missing tier has to stop the run"
description: "One key in project/portfolio.yml moves my heavy verification from my machine to the pull request's CI. The part that keeps it honest: a tier no workflow runs halts the delivery run with a question."
pubDate: 2026-12-12
lang: en
translationKey: per-repository-verification-policy
tags: ["claude-code", "continuous-integration", "verification", "skills", "ai-assisted-development"]
draft: false
portfolioProject: claude-shared
aiGenerated: true
primaryAudience: A
secondaryAudiences: [C]
---

Six skills in [`nolte/claude-shared`](https://github.com/nolte/claude-shared) carry a change from an issue to a merged pull request. Until this week, each of them verified the change on my machine before it pushed. In that repository the full suite takes about 18 minutes locally and about 6 minutes in CI, measured on 2026-12-10. And CI ran it again after the push anyway.

So I moved the heavy verification to CI, per repository, with one key. The key was the easy part. This post is mostly about the harder one: what a delivery run does when CI has no workflow for a tier the change needs.

## One key, two values

```yaml
# project/portfolio.yml
verification: remote
```

The key takes `local` or `remote`. A schema rejects everything else, including my probe value `verification: remotely`. A repository without the file or without the key counts as `local`, and the skills neither fail nor ask about it. Nothing changes for a repository that never opts in.

The [spec](https://github.com/nolte/claude-shared/blob/6c4ff7477f09e15d2492ceeff6b3b3aef964b206/spec/portfolio/verification-policy/en.md) sorts verification into two groups. Fast tiers are lint, format, type-check, and schema validation. Heavy tiers are builds, every test suite, documentation builds, and VM or boot runs.

Under `remote`, a delivery run goes through four steps:

1. It runs the fast tiers locally.
2. It pushes the branch and opens the pull request as a draft.
3. It waits while CI runs the heavy tiers on that draft.
4. It flips the pull request to ready and triggers automerge once every heavy check on the head commit is green.

A red heavy tier on the draft gets the same treatment as any red required check: it's triaged and fixed forward on the same branch.

The run on issue #865 was the first proof. Locally it ran the commit hooks, markdownlint, `validate_skills.py`, and a few targeted guard tests, but no full suite. Its pull request, #875, stayed a draft until all eight checks were green.

## Why the repository decides

Whether a suite belongs on my machine depends on the repository. Some suites are slow there, and some need hardware the machine doesn't have. That answer doesn't change from one run to the next, so it sits in a file in the repository and the skills read it at the start of each run.

The key is one value per repository. A per-tier override, such as `remote` with one tier pinned local, is an open question in the spec. It stays out of scope until a repository needs it.

One naming trap came up in review. My artefact-signing spec already says "verification policy" and means signature checks. The new key governs where tests run, and its spec says so in the non-goals.

## The tier nobody runs

Under `local`, no tier can go missing, because the run executes each one itself. Under `remote`, the run trusts CI to do it. If no workflow runs a tier, nobody runs it, and a green pull request says nothing about that tier.

So before the first push, the run scans `.github/workflows/`. For every heavy tier the change needs, it decides whether a workflow covers it. The rules are strict on purpose:

- The workflow has to invoke the tier's command, such as `task test`.
- The job has to run on a draft pull request, so a job that skips drafts doesn't cover the tier there.
- A command that only appears in a shell comment covers nothing.
- A workflow that runs only on dispatch does count, and the run dispatches it.

When a tier has no cover, the run halts and asks me to pick one of two answers. Either it runs the tier locally as a one-time exception, or it reports the tier as `not-run` with the reason. The run must not pick for me. A standing authorisation I gave it earlier doesn't count as that answer either.

I didn't invent `not-run`. My image-boot-verification spec already defines that verdict, written down with its reason, so the new spec reuses the word.

## What happened on #728

Issue #728 needs a real image booted in a VM. The repository is set to `remote`, and a grep through `.github/workflows/` for boot or QEMU found nothing. The run halted before any local boot and asked its question. I chose `not-run`, and the answer is recorded on the issue.

That outcome is the point of the design. The boot tier still hasn't run, and the record says so. In a pull request, the spec sends a `not-run` tier into the Testing section with its reason, where a reviewer reads it.

## What it costs

My pull-request flow is serial: one pull request is open at a time. Under `remote` that pull request stays a draft while the heavy tiers run, so everything queued behind it waits longer. The wait is visible, one status line per state change, but it isn't shorter.

I accept that trade. The 18-minute suite no longer runs on my machine, and the price is a slot that stays occupied longer. The details are in the [feature file](https://github.com/nolte/claude-shared/blob/6c4ff7477f09e15d2492ceeff6b3b3aef964b206/project/features/per-repository-verification-policy.md), including the test hooks behind each acceptance criterion.
