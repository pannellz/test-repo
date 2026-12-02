# Using FunctionPoint from Your Phone with Claude

This explains how Claude can work in FunctionPoint (FP) when you're using Claude Code from your phone, what was set up to make that possible, and what to do if it stops working.

## The short version

When you use Claude Code on your phone, Claude isn't running on your phone. It runs on a computer in the cloud that Anthropic provides for each chat. By default, that cloud computer isn't allowed to reach FunctionPoint, and it doesn't know your FP login.

We changed two settings so that it can:

1. **Let FunctionPoint through.** The cloud computer is now allowed to connect to FunctionPoint's system.
2. **Save your FP login.** Your FP username and password are stored in your Claude settings, so Claude can sign in to FP as you.

With both in place, your FP skills (task creator, notes, recurring tasks, timesheets, campaign builder) can run from your phone the same way they run on your computer.

## How it works, step by step

When you ask something like *"How much free time does MacKenzie have next week?"*:

1. You type the request on your phone.
2. Claude's cloud computer picks up the right FP skill.
3. The skill reads your saved FP username and password from the settings.
4. It signs in to FunctionPoint as you and gets a temporary access pass for that session.
5. It does the work: looks up availability, previews tasks, and so on.
6. Anything it creates in FP shows **"Assigned by: Zach Pannell,"** just as if you'd made it by hand.

Your skills still show you a preview and wait for your OK before posting anything to FP. That hasn't changed.

## What was changed

Both settings are in Claude's environment settings. On the claude.ai website, tap the environment name (**Default**) at the top of a Claude Code chat, then **Edit**.

The phone app may not open this menu. If it doesn't, use **claude.ai/code** in your phone's web browser, or use a computer.

### 1. Network access

| Setting | Value |
|---|---|
| Access level | **Limited** |
| Allowed domains | `api-platform.functionpoint.com` |
| Allow package managers | **Checked** (leave it on) |

This is the only outside address that was added. Everything else stays blocked as before.

### 2. Environment variables

```
FP_USERNAME="Zach Pannell"
FP_PASSWORD="(your FP password)"
```

- The username is your FP login name, not your email.
- Keep the quote marks.
- These are the same two names your FP skills already look for on your computer, so the skills didn't need any changes.

**Settings changes only apply to new chats.** After changing either setting, start a new Claude Code chat.

## What works from your phone, and what doesn't

**Works from your phone:**
- Checking someone's availability and creating, moving, or deleting FP tasks
- Reading and replying to FP notes
- Setting up the monthly recurring tasks
- Syncing Asana tasks to FP timesheets
- Opening new campaigns and jobs in FP

**Still needs your computer:**
- **Dropbox job folders.** The cloud computer can't reach your Dropbox, so the folder step of the campaign builder has to wait until you're at your desk.
- **Job Billing Status = Billable.** FP doesn't let any automated tool set this. It's always been a manual step in FP.

## About your password

Your FP password is stored in plain text in the environment settings. Here's what that means:

- **Who can see it:** anyone who uses this Claude environment. If it's only your account, that's only you. The settings page shows a warning about this.
- **What can read it:** anything Claude runs in your Claude Code chats. That's what lets the FP skills sign in.
- **Never paste your FP password into a chat.** It only belongs in the settings page. If Claude ever asks you to type it into a chat, that's a mistake.
- **To remove it:** delete the `FP_PASSWORD` line from Environment variables and save.
- **If you change your FP password:** update the `FP_PASSWORD` line too, or FP sign-ins will fail.

## Checking that it works

In a new Claude Code chat, type:

> Check my FP task setup

It should say setup looks good and that tasks will show "Assigned by: Zach Pannell."

## If something goes wrong

| What you see | What it usually means | What to do |
|---|---|---|
| Login failed | Wrong username or password saved | Check that `FP_USERNAME` is your FP login name, not your email. Re-type the password in settings, then start a new chat. |
| Can't connect, or the connection is refused | FunctionPoint isn't in Allowed domains | Check Network access. It should be **Limited**, with `api-platform.functionpoint.com` on its own line. Save, then start a new chat. |
| Username or password "not set" | The chat started before the settings were saved | Start a new chat. |
| Worked before, now fails at login | Your FP password changed | Update `FP_PASSWORD` in settings and start a new chat. |
| The environment menu won't open | The phone app doesn't support editing it | Use claude.ai/code in your phone's web browser, or use a computer. |

## Setting this up for someone else at FMS

Each person sets this up in their own Claude account, with their own FP login, so tasks they create show their own name. The steps are the same: add `api-platform.functionpoint.com` under Network access, add their own `FP_USERNAME` and `FP_PASSWORD` under Environment variables, then start a new chat and run *"Check my FP task setup."*

---

*Set up and written in December 2026. If FunctionPoint changes its web address, or Claude's settings pages are renamed or moved, parts of this guide will need updating.*
