---
name: erp-task-implementation-planner
description: Build an implementation plan for an ERP TaskTracker task by reading the task, related epic, epic comments, epic implementation plan, and relevant repository code.
---

# ERP Task Implementation Planner

## Scope

Build a repository-specific implementation plan for a TaskTracker task.
The skill must gather ERP context first, then inspect the local codebase, and finally return the plan in chat.
The skill must treat `visary-main-api` as the upstream platform source used by the current repository through NuGet packages.
The default planning strategy is to solve the task inside the current repository by using the functionality, contracts, and extension points that already exist in `visary-main-api`.
Changes in `visary-main-api` should be considered only when they are clearly needed and materially improve the solution.
All communication with the user and the final plan must be in Russian.

## Required Inputs

- Task URL or task ID.
- Access to ERP through `tasktracker-api`.
- Access to the current repository.
- Access to `https://gitlab.pba.su/gisogd/visary-main-api`, branch `master`.
  If this access is unavailable, the agent must state that explicitly in chat.
  The user may explicitly allow skipping this step.

## Workflow

1. Use `tasktracker-api` as the only entry point into ERP.
2. Read the task from the provided URL or ID with:
   - `python api.py -m get_task_query_get_task_id --task-url <task_url>`
   - or `python api.py -m get_task_query_get_task_id --posarg <task_id>`
3. Extract at least:
   - task ID
   - task title
   - related epic ID, if present
   - project or subsystem
4. If the task has a related epic, read the epic with:
   - `python api.py -m get_epic_query_get_epic_id --posarg <epic_id>`
5. If needed, read epic tasks with:
   - `python api.py -m get_task_in_epic --arg epic_id=<epic_id>`
6. Read epic comments with:
   - `python api.py -m get_epic_comment --arg task_id=<epic_id>`
   Note: the parameter name must remain `task_id`.
7. In epic comments, look for a concrete implementation-plan reference:
   - `implementation plan`
   - `epic plan`
   - `design`
   - `solution`
   - links to markdown files, ERP tasks, PRs, or documents
8. If multiple plan candidates exist, prefer:
   - an explicit epic plan link
   - the most recent relevant comment
   - the most authoritative source when visible in comment metadata
9. Open the epic plan by link type:
   - local or repository path: read directly
   - ERP link: read through `tasktracker-api`
   - external HTTP(S) link: open the document directly
10. For GitLab links on `gitlab.pba.su`, use `~/.config/cagent/gitlab_pba_token` if available.
    Do not save tokens into the repository or into the skill.
11. Only after reading the epic and epic plan, read task comments with:
   - `python api.py -m get_task_comment --arg task_id=<task_id>`
12. Re-evaluate the current task scope using:
   - task description
   - task comments
   - epic constraints
   - epic plan decisions
13. Inspect the current repository codebase only after ERP context is collected.
14. Inspect the `visary-main-api` codebase on branch `master` after the current repository has been reviewed.
    Use the smallest relevant set of files, modules, and layers in that repository as well.
    If access to `visary-main-api` is unavailable, report that in chat and ask the user whether to continue without this step unless the user already explicitly allowed skipping it.
15. Reconcile findings from both codebases before drafting the plan:
    - current repository implementation details
    - `visary-main-api` implementation details
    - cross-repository contracts, abstractions, and conventions
16. Determine whether the task can be implemented in the current repository by relying on the already existing `visary-main-api` behavior and contracts.
17. Only if that is not sufficient, identify the minimal justified changes in `visary-main-api` that would improve the solution.
    Such changes must:
    - preserve current behavior;
    - fit the existing `visary-main-api` concepts and architecture;
    - be presented as a separate optional block, not as the default implementation path.
18. Identify the smallest set of files, modules, and layers relevant to the task across both codebases.
19. Produce a concrete implementation plan with:
   - mandatory changes
   - validation and checks
   - risks and open questions
20. Return the plan directly in chat.

## Constraints

- Do not invent missing ERP data.
- If no related epic is found, continue with task-only context and state that limitation explicitly.
- If the epic plan is missing or inaccessible, continue with available inputs and state that limitation explicitly.
- Do not expand the task scope to the whole epic without evidence.
- Do not inspect code before reading task, epic, epic comments, and epic plan when available.
- Do not draft the final implementation plan until both codebases have been reviewed:
  - the current repository
  - `visary-main-api` branch `master`
- If `visary-main-api` cannot be accessed, state that limitation explicitly in chat.
- The `visary-main-api` review step may be skipped only if the user explicitly allows skipping it.
- Default to a plan that changes only the current repository and uses the existing `visary-main-api` functionality available through current packages and contracts.
- Propose `visary-main-api` changes only when they are clearly justified.
- Any proposed `visary-main-api` changes must be isolated in a separate explicit block for the user.
- Any proposed upstream change must preserve current behavior and stay aligned with the existing `visary-main-api` architecture and conventions.
- If no `visary-main-api` changes are needed, make that explicit instead of implying them.
- Do not write the plan back to ERP.
- Do not create files such as `/tasks` unless the user explicitly asks for that.
- Keep the final plan implementation-oriented, not speculative.
- Use concrete file paths, modules, and layers whenever they can be identified in either codebase.
- Communicate with the user only in Russian.
- Return the final plan, observations, risks, and source summary only in Russian.

## Output

Return the result in chat in Russian using this structure:

```md
## Источники

- Task: <url-or-id>
- Epic: <url-or-id-or-missing>
- Epic plan: <link-or-missing>

## Кратко

Короткое описание задачи и ее места внутри epic.

## Наблюдения

- Что известно из задачи
- Что добавляет epic
- Что требует epic plan

## Затронутая реализация

- Релевантные модули, файлы и слои

## План реализации

1. Шаг 1.
2. Шаг 2.
3. Шаг 3.

## Проверка

- Проверка 1
- Проверка 2

## Риски и вопросы

- Риск 1
- Вопрос 1

## Изменения в Visary

- Только если действительно нужны
- Отдельно от основного плана
- С объяснением, почему текущих возможностей недостаточно
```

After the plan, list in Russian which sources were actually read:
- задача
- epic
- комментарии epic
- план epic
- текущая кодовая база
- `visary-main-api` master

If the epic plan was not found or could not be read, say that explicitly in Russian.
If `visary-main-api` was not accessible or the user explicitly skipped that step, say that explicitly in Russian.
