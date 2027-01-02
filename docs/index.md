---
title: Introduction
description: What Chuggy is, the words it uses, how to start, and how to do the things people ask for most.
---

# Introduction

Chuggy is the project tracker that runs your agents. You describe a piece of
work in a ticket. An agent does it on a machine of yours, checks and other
agents evaluate it, a person approves it where you want one to, and Chuggy
merges it into your repository or opens a pull request.

These docs are being rewritten. This page has what you need to start, and
`chug help` describes every command.

## The words

- **Tenant.** Your organization's space. People hold roles in it.
- **Project.** A set of tickets and the repositories they change. Each
  repository is a **destination**, known by a name such as `main`.
- **Ticket.** One piece of work for one destination: its instructions, the
  tickets it depends on, who does it, how it is judged and how it is delivered.
- **Catalog.** The `.chug` directory in your repository. It holds the agents,
  prompts, evaluation plans and finalizers that tickets name. A ticket keeps
  what the catalog said when the ticket was created.
- **Runner.** A program on your own machine that runs the agents and checks.
  Your Claude or Codex sign-in stays on that machine.
- **Epic.** A list of tickets with one goal.
- **Assistant.** An agent that answers you in the console's chat and proposes
  changes for you to accept.
- **Conductor.** An agent that keeps your tickets moving while you are away.

## A ticket's life

1. **Pending.** It is created, and nothing runs. The console shows it as Ready,
   or as Blocked while a ticket it depends on is not Done. It does not start by
   itself when it becomes Ready.
2. **Work.** Someone dispatches it, and an agent makes the change.
3. **Evaluation.** The stages of its plan run in order, such as tests, an
   agent's review and a person's approval. A failure sends it back to Work with
   the findings, until its work cycles are used up.
4. **Finalization.** The change is merged, or opened as a pull request.
5. **Done.**

A ticket that cannot go on is **Escalated**. Its page in the console says why,
and `chug status <number> --history` shows what its tasks answered. If the cause
is gone, resume it. If its instructions were wrong, replace it, because only a
Pending ticket can be changed: create a better one, point the tickets that
depend on the old one at the new one with `chug update`, and revoke the old one.

A task that stays `Waiting` has nobody to do it yet. In a person's stage, such
as `Approval`, it waits for a person, and `chug review list` shows those that
wait for you. Any other task waits for a runner. The runner may be stopped or
busy, lack something the task requires, or work for someone other than the
person who started the ticket.

## Start

Hosted Chuggy is invitation-only. Ask for a tenant at <https://chug.gy>.

1. Sign in to the console, <https://chug.chug.gy>, and choose your tenant.
2. Use the machine that will run the work: a Mac or a Linux machine with Node
   22.6 or later, git, and Claude Code or Codex, signed in. Put your own names
   for the tenant and the project here:

   ```sh
   curl -fsSL https://chug.chug.gy/client/install.sh | sh
   export PATH="$HOME/.local/bin:$PATH"
   export CHUGGY_SERVER=https://chug.chug.gy
   export CHUGGY_TENANT=acme CHUGGY_PROJECT=shop
   chug login
   chug project create "$CHUGGY_PROJECT"
   ```

3. Install the [GitHub App](https://github.com/apps/chuggy-app) on your
   repository. Then add the repository in the project's settings in the console,
   as `owner/name`, with the branch to merge into and the name `main`. GitHub
   asks you to confirm that you administer it.
4. In a checkout of the repository, run `chug catalog start`, with
   `--test "<command>"` if it has tests. Commit and push `.chug`. Then an
   administrator runs the last command it printed, which lets people create
   tickets of this kind.
5. Run `chug setup`. It shows what it will do and what you must fix first, such
   as the Claude or Codex credential the runner needs. Then `chug setup --yes`
   starts your runner and your assistant.
6. Create the ticket that comes with the catalog, and start it. If you gave a
   test command, use `tests-and-review.yaml` instead. `chug create` shows the
   ticket's number, here 1:

   ```sh
   chug create .chug/tickets/review.yaml
   chug dispatch 1
   chug status 1
   ```

   When it waits for your approval, read the change in the console and approve
   it there, or with `chug review pass 1`.

## How to

**Change how tickets are done.** Edit the catalog, commit it and push it. Then
an administrator runs
`chug ticket-configuration-allowance set standard <ticket file>...`. It replaces
the list, so name a ticket file for each kind of ticket people may create. New
tickets follow the new catalog. To move a Pending one to it, use `chug update`.

- Run tests first: add a stage before the review in the plan. To see one,
  run `chug catalog start --test "<command>" --catalog <new directory>`.
- Leave out the person's approval: take the stage `Approval` out of the plan.
- Choose the agent: a task with an agent lists agents under `preferences`. The
  first one the runner has does the task. If it has none of them, another agent
  it has does.
- Open a pull request instead of merging: make `finalizing/propose.yaml` with
  the line `kind: Propose`. In the ticket, under `destination`, write
  `finalizer: finalizing/propose.yaml`. The ticket is Done once the pull request
  is open. Add the line `options: { doneWhen: merged }` to have it wait for the
  merge, which it should where other tickets depend on it.

**Add a person.** The tenant's owner invites them by email in the console, on
the People page, with a role. `role-viewer` only looks, `role-contributor`
creates and starts tickets, and `role-reviewer` approves. If they will run a
runner or an assistant of their own, let them connect machines in the same form.

**Run work on another machine.** Do step 2 there without its last line, then run
`chug setup --parts runner`, and again with `--yes`. This runner takes the work
of tickets you started, one task at a time. For more at once you run a runner of
your own: see `chug help setup`, and `--capacity` in `chug help runner`.

**Keep tickets moving while you are away.** In a checkout of the repository, run
`chug setup --parts conductor`, and again with `--yes`. Then tell it what you
want in `chug conductor chat`. It may create tickets, and start, resume and
revoke yours. Its role does not let it approve. It is an agent with a shell, and
can do on that machine what you can.

**Use Chuggy from Claude or another agent.** Add `https://mcp.chug.gy` as a
connector or MCP server, and sign in.

## If you are an agent helping someone

- `chug help <command>` gives a command's arguments and options. Read it before
  you use one.
- `chug resolve <ticket file>` checks the ticket and the catalog files it names,
  and creates nothing. Run it after every change to either.
- `chug status` lists the open tickets, and the tickets a Pending one waits for.
- To create, start, approve or revoke is the person's decision. Ask first.
