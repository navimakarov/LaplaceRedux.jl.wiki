# Sprint retrospective

## Context
- Location: Online
- Date: Wed May 21
- Time: 14:00
- Attendees:
  - Team 11D:
    - Mark Ardman
    - Severin Bratus
    - Adelina Cazacu
    - Andrei Ionescu
    - Ivan Makarov
- Scrum-master: Severin Bratus

## Retrospective

### 2. Sprint Review
- Review progress made during the sprint.
- Discuss any tasks that were not completed and determine if they need to be carried over to the next sprint.

#### KFAC

Assigned to Severin, Ivan, Andrei.

Successfully completed with multi-class Fisher, despite at some point seeming infeasible.

Looking back, we were right in assigning 3 people to KFAC since it was indeed an involved issue. At the same time, once one of us understood the topic, it was worth involving only two people.

#### MLJ

Assigned to Mark. Completed successfully.

MLJ support was not as straight-forward as we assumed it would be, perhaps assigning one person to work on it instead of KFAC would have made sense.

#### Extensive testing comparing to Pytorch

Assigned to Adelina. Completed successfully, for all applicable combinations, including tests for KFAC.

A long-running issue as well. Took longer than we did expect.

#### Low-rank

Could-have, discarded.

In parallel to the development of KFAC, Andrei has also examined if we should pick up the low-rank Laplace approximation issue, however he found it was not a feature we could implement in a short lapse of time before the project end. Thus Andrei was assigned to the pipeline-improvement issue, which we had planned to do since the mid-term presentation. 

#### Pipeline improvement: benchmark

Assigned to Andrei. Completed successfully.

### 3. Sprint Retrospective
- Discuss what went well and what did not go well during the sprint.
- Brainstorm ideas for improving the process in the next sprint.

The last sprint lasted longer than one week, since we had multiple long-running and challenging issues (Blk-diags + MLJ + Testing).

For future note, do insist on dividing issues into sub-tasks granurarly, and specifying the expected issue criteria in technical concrete terms: For instance, the Block-diagonal Hessian approximation issue specification was somewhat unclear -- we assumed it was synonymous with KFAC, yet KFAC is not applicable to regression. The issue is in our lack of expertise -- if have researched the topic in more depth, we would not have made an imprecise issue description (which requires an effort by itself).

### 4. Action Items
- ~~Assign tasks to team members for the next sprint.~~
- ~~Set goals and priorities for the next sprint.~~
- N/A, no next sprint
