## When and Where?
Meetings take place three times a week. If you want to participate simply [join our Slack channel](https://join.slack.com/t/ui-fundamentals/shared_invite/enQtNTIzOTU0Mzc2NTc5LThlOTYxOGE3NGIzZDY3MGYyNjRiYWFlM2U0OGFjMGQ5YTA1MWU0ZjRjOTZmMGIzYWU1MmMyNzNjMjJhNzZhYzY). You will find up to date information (date, how to join the meetings) there.

## Agenda for the Next Meeting
- Support the concept of *Portals*: We have some components that render content that must always be on top of everything else (Popover, ContextMenu, …). At the moment this does not always work because the displayed content is nested inside the generated HTML. A workaround is to render it in the `<body>`-element which is currently not supported by Fundamental and Fundamental Vue. However there are way. (Chris)
- Improving the linter configuration: At the moment tslint is configured by only using a minimal set of rules. The reason for that is twofold:
  1. I wanted to start with a minimal set of rules because I don't like rules in general. 😇
  2. I found that most of the tslint-rules don't really work.
  
    But now more and more people contribute and it hurts my solve to not approve a PR because of formatting issues. I would like discuss what we wanna do about it. Can we simply use eslint? Do we have a tslint pro on the team? :) 
- Migrating to SFC
