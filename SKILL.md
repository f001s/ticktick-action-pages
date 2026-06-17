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

## Full Example

Use this when turning a collected note into a real weekly task.

Source note title:

```text
菜谱 | 红油鸡胸肉
```

Task title:

```text
做一次红油鸡胸肉，认真吃顿晚饭
```

Recommended `desc`:

```md
# 晚饭行动页

## 来源
[菜谱 | 红油鸡胸肉](https://ticktick.com/webapp/#p/PROJECT/tasks/SOURCE)

## 这一条是干嘛的
**给自己做一顿有热气、有味道、值得坐下来吃完的饭。**

## 为什么我替你挑它
生活有时候不是靠大计划撑起来的，而是靠一顿像样的晚饭。你不是在完成菜谱，你是在照顾自己。

## 怎么做会最顺
1. 先看原笔记，确认主要食材够不够
2. 不够就用现有材料凑，不强求完全复刻
3. 做饭时别开太多别的事，让这顿饭有一点中心感
4. 盛出来坐下吃，不边走边吃

## 完成标准
- 主菜做出来了
- 认真吃完这一顿
- 吃的时候尽量不赶时间

## 允许你这样完成
- 少一个配料没关系
- 味道普通也没关系
- 只要这顿饭让你感觉自己被好好接住一点，就算赢了

> 记录一句：这顿饭里，哪一口最像生活？
```

Recommended `items`:

```text
- 打开来源菜谱，确认主要食材
- 买齐或用现有材料凑齐主要部分
- 做出红油鸡胸肉，不追求完全复刻
- 坐下来认真吃完这一顿
- 记一句：哪一口最像生活
```

Back-link to add to the source note:

```md
---
本周生活安排任务：
[做一次红油鸡胸肉，认真吃顿晚饭](https://ticktick.com/webapp/#p/PROJECT/tasks/TASK)
```

## Weekly Template

Use this when the user wants a one-week life plan built from existing TickTick notes and tasks.

Pick a small set with range:

- 1 body item: walk, run, stretch, sleep reset
- 1 food item: cook, grocery, sit-down meal
- 1 admin or health item: booking, paperwork, checkup
- 1 aesthetic input: film, reading, photography, music
- 1 out-of-home or social item: cafe, meal out, short visit, small outing
- 1 closing reflection item

Recommended weekly rhythm:

```text
Day 1: body
Day 2: food
Day 3: admin/health
Day 4: film or reading night
Day 5: skill or aesthetic hour
Day 6: outside meal or outing
Day 7: short written reflection
```

For each weekly item:

1. Link the source note in `desc`.
2. Write why it was chosen in humane language.
3. Add 3-5 `items` that are small enough to complete.
4. Add one reflective question at the end of `desc`.
5. Add a back-link from source note to created task.

## Notes

If the task already exists, update it in place instead of duplicating it. If the note is better left as reference, keep it as a source and create the task only when there is a real next action.
