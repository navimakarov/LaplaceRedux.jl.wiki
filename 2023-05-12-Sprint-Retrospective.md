### 2. Sprint Review
- Review progress made during the sprint.
- Discuss any tasks that were not completed and determine if they need to be carried over to the next sprint.

1. Mark has set up the CI/CD pipeline component with test coverage and formatting.
2. Adelina & Mark close to resolving the Autodiff issue.
3. Ivan & Severin close to resolving the Jacobian computation for multi-class problems.
4. Andrei completed has completed adding documentation as comments across the package.

In above cases 2. and 3. the issues in the codebase are not fixed per se, however the client did not expect us to fix them at this stage, as they are intertwined with issues we are to encounter later on (e.g. *Multi-dimensional arrays for gradients and Jacobians #3*). 
The client has said in their mind the issues of the *Getting Started* section of the project are dealt with.

Tasks 2. and 3. will be carried over to next week, as we have now investigated and pinpointed the core reasons behind the malfunction, we can now better-equipped to think of ways to implement solutions for these bugs.

### 3. Sprint Retrospective
- Discuss what went well and what did not go well during the sprint.
- Brainstorm ideas for improving the process in the next sprint.

We are satisfied with our progress so far:
We are now in more in the know of the packages' internals, and we satisfy our client's expectation.

We have discussed meeting and working in-person, as it helps gets ideas across and search for solutions together (cf Rubber Duck Phenomena).
We established that we would strive to work together on Mondays and Tuesdays, as this is when Mark is coming to Delft from Hilversum anyways for compulsory activities.
To meet in person, everyone should seek to book rooms, at the library and elsewhere.

### 4. Action Items
- Assign tasks to team members for the next sprint.
- Set goals and priorities for the next sprint.

#### *Core* Issues
Andrei & Severin work on refactoring Jacobians and Gradients as multi-dimensional arrays (#3).
Ivan works further on multi-class support (#1).
Mark & Adelina continue to work on auto-differentiability of `predict` (#2).

#### Other Issues
GGN hinges on multi-dimensional arrays, Ivan will research this after fixing multi-label classification.
Subnet Laplace (including last-layer Laplace) does not hinge on the other issues, assigned to Mark and Adelina (after autodifferentiation)
Block-diagonal approximations also not hinge on the other issues, yet are much harder to grasp than Subnet laplace, not assigned.

### Meta:

Is this format of retrospective good enough?
TODO See the tabular format of SEM