---
wordpress_id: RB-1797389574
layout: post
title: Using Rex + Claude
---

[Rex](https://www.superlogical.com/rex) is a new terminal that comes from [Superlogical](https://superlogical.com), a company started up by Mitchell Hashimoto. This terminal and its features are explained in [agonizing detail by Flavio Copes (or, his AI) in his article](https://flaviocopes.com/rex/).

One of the ways that I use Rex is as a way of managing my simultaneous Claude sessions for different workstreams. I was previously using a combination of Orca and iTerm for this and I think that Rex is a good combination of both of those tools.

Rex has this concept of "Sessions" within windows, which are groups of different tabs that start out having a randomised name like `calm-sierra`, but you can name them anything.

My top session in Rex is called "HQ" and the top tab in that is a Claude Code session called "Coordinator". That is where I manage the remaining sessions and tabs from.

![Rex sidebar](/images/rex/sidebar.png)

To start a new piece of work, I ask the coordinator to "start a new session for #6115", where that number is a reference to something on GitHub and it will:

1. Open an entirely new Rex session using the `rex` CLI
2. Check out to a new worktree for this work (using a homebrew `pnpm` task)
3. Start up a Claude code tab within that session
4. Set up a worktree-specific application stack

Then from the coordinator session I can tell it `For #6115: [message goes here]` and Rex handles sending those messages out to the particular Claude tab running under that session.

The sub-sessions manage watching CI for changes, and they report anything they find back to the coordinator. Then I can do what I need to do mostly from that process without having to keep jumping between tabs.

If I do need to switch into one, I can use Rex's session picker to do that (Cmd+K), or I can ask the coordinator to devise some arcane chain of `rex` CLI commands that will do the same thing.

What I like about Rex is that it's not specific to AI agent tooling. I can run different processes inside it like `pnpm` tasks, Ruby servers, or just traditional terminal windows as well.
