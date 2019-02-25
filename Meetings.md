## When and Where?

Each Monday we have a meeting at 3 PM (CET). If you want to participate you can:

- [Join our Slack channel](https://join.slack.com/t/ui-fundamentals/shared_invite/enQtNTIzOTU0Mzc2NTc5LThlOTYxOGE3NGIzZDY3MGYyNjRiYWFlM2U0OGFjMGQ5YTA1MWU0ZjRjOTZmMGIzYWU1MmMyNzNjMjJhNzZhYzY)
- [Join the meeting](https://us04web.zoom.us/j/788648613)
- [Import the meeting schedule](https://us04web.zoom.us/meeting/788648613/ics?icsToken=a4fb9f3087c9416b8ec3fb03a058c0501993721b32dc816adcdfc016afa2da21)

## Agenda for the Next Meeting

* More tests: We would like to have more tests. @Ramina [made a nice table](https://github.com/SAP/fundamental-vue/wiki/Tests) showing where we are and what is missing. Let's talk about this and see how everyone feels about it. (@Ramona)
* Automatic Releases: A quick intro (@Chris)
* Q/A + Code Review Sessions with [Chris Fritz](https://vuejs.org/v2/guide/team.html) (@Chris)
  - Next Session
  - Organization: What do we want to discuss there? Where do we want to collect topics? Which format?
* Learnings from Q/A Session with Chris F.: (detailed writeup required)
  - Our input components can be improved
  - Provide/Inject usage can be simplified by having more specialized components. For example having a `FdButtonGroupButton` component that can only be used inside an `FdButtonGroup`.
  - `VNode`s are readonly. We have to find out places where we are modifying VNodes.
* [Thorstens Talk](https://github.com/LinusBorg/talks/tree/master/2019-02-15%20Vue.js%20Amsterdam) should be considered and possibly adopted


## 1st. February Minutes 
**Portals**
Support the concept of *Portals*: We have some components that render content that must always be on top of everything else (Popover, ContextMenu, …). At the moment this does not always work because the displayed content is nested inside the generated HTML. A workaround is to render it in the `<body>`-element which is currently not supported by Fundamental and Fundamental Vue. However there are ways.

Results:
* The Fundamental React implementation already is using portals for the modal dialog. Let's see how it is done there.
* Effects on accessibility and styling due to changed HTML structure.


**TSLint**
Improving the linter configuration: At the moment tslint is configured by only using a minimal set of rules. The reason for that is twofold:
  1. I wanted to start with a minimal set of rules because I don't like rules in general. 😇
  2. I found that most of the tslint-rules don't really work.
  
But now more and more people contribute and it hurts my solve to not approve a PR because of formatting issues. I would like discuss what we wanna do about it. Can we simply use eslint? Do we have a tslint pro on the team? :) 

Results:
- Let's ask the angular guys.

**Dog Feeding-Feedback**
The first results from the dog feeding are in. Killian will make a list about potential areas for improvement in the wiki.

**SFC Migration**

Ongoing