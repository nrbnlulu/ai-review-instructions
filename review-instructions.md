Write a codereview by diffing with the main branch (make sure it is up to date with origin) or the branch your pr is stacked up on.

- output in markdown format
- include these catagories: bug, performance, nit, typo, DX (i.e bad api's), UX (adapters, graphql etc in case thats a backend repo, and UI exp issues if thats a ui), code-smell 
- always check whats the aproach of the repo to do things and review based on that.
- make sure you have the full context of what a change is intended to do, even it it is outside the git diff so you'd have the full context.
- sort by catagory, then severity: ![critical](https://www.gstatic.com/codereviewagent/critical.svg), ![high](https://www.gstatic.com/codereviewagent/high-priority.svg), ![medium](https://www.gstatic.com/codereviewagent/medium-priority.svg), ![medium](https://www.gstatic.com/codereviewagent/low-priority.svg),
(USE the IMAGES)
- write the output to REVIEW_<branch-name>__diff_main.md
- do not write out the instructions u were provided at the header, the header should be very minimal, covering the goal of the PR and how it did its changes.

### example output

```md
### AI-CODEREVIEW Branch: foo baz
PR Ref: <git ref of the latest commit when reviewed>
Main Ref: <git ref of the latest commit on main>

### Goal

<the goal this pr is trying achieve in short>

### How

<summary of the changes and how they address the pr topic>

### Findings
<details>
  <summary>Bugs 🐛{{number of lints found}}</summary>  

 
![critical](https://www.gstatic.com/codereviewagent/critical.svg)
#### 1. the logic in X function may cause Y

```code
this code caused a 
```
and when called like so
```code
yada yada
```
it will cause this bug...

#### 2. etc...

</details>
<details>
  <summary>Nits 💅{{number of lints found}}</summary>  

#### 1. etc...
same format
> can also add here a quote from the review instructions that violated
</details>
### Minimalistic checklist

<all the above lints same ordering so that developers can checklist them interactively>
  
#### Bugs 🐛:
- [ ] ...
  
```
