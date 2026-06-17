---
name: ticktick-action-pages
description: Create and reorganize TickTick tasks into linked action pages with Markdown rich text, checklist steps, and source-to-task back-links.
---

# Ticktick Action Pages

## Overview

Use this skill when a TickTick note or task should become a cleaner action page: source, why it matters, how to do it, completion criteria, and structure.

## When To Use

- A note should become a task you can actually complete.
- A task needs clearer steps, tone, or scope.
- A weekly plan should feel humane, not overloaded.
- You want bidirectional links between a source note and a new task.

## Core Pattern

For each selected item:

1. Keep or create the task.
2. Put the rich explanation in `desc`.
3. Put the executable steps in `items`.
4. Add a Markdown link back to the source.
5. Add a Markdown link from the source back to the task.

## Format Rules

- Use `desc` for context, reasons, links, light motivation, and completion rules.
- Use `items` for the real checklist.
- Prefer Markdown links like `[title](url)` over raw URLs.
- Prefer short, concrete steps over large vague tasks.
- Keep dates, reminders, and titles unchanged unless the user asks otherwise.
- Favor humane scope: a week should include work, rest, food, movement, and one small reflective close.

## Recommended Action Page Shape

```md
# Title

## 来源
[source note](url)

## 这一条是干嘛的
一句话说明它的作用。

## 为什么我替你挑它
挑选理由，写得像人。

## 怎么做会最顺
1. ...
2. ...
3. ...

## 完成标准
- ...

## 允许你这样完成
*留一点弹性，不要把生活写成审判。*

> 留一句回看问题。
```

## Notes

If the task already exists, update it in place instead of duplicating it. If the note is better left as reference, keep it as a source and create the task only when there is a real next action.
