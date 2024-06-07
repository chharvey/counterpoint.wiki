Description of labels for Issues and Pull Requests.



# `.domain`
What code the issue affects.
- <code style="background-color: #c5def5;">.domain.language</code> [light blue]   : The issue relates to the language specification, including syntax, semantics (static or dynamic), or abstract algorithms.
- <code style="background-color: #d4c5f9;">.domain.core</code>     [light purple] : The issue relates to the built-in library modules.
- <code style="background-color: #bfdadc;">.domain.compiler</code> [light teal]   : The issue relates to the compiler behavior and code generation.
- <code style="background-color: #f9d0c4;">.domain.runtime</code>  [light orange] : The issue relates to the runtime system, and how a compiled program is executed.



# `.topic`
The topic(s) that the issue covers.
- <code style="background-color: #1d76db; color: #ffffff;">.topic.meta</code>          [blue] : An issue about this project, its repository, the team, branding, publicity, or general direction of development.
- <code style="background-color: #1d76db; color: #ffffff;">.topic.generics</code>      [blue] : Generic typing (type variables).
- <code style="background-color: #1d76db; color: #ffffff;">.topic.nominal</code>       [blue] : Nominal typing: checking assignability by name.
- <code style="background-color: #1d76db; color: #ffffff;">.topic.destructuring</code> [blue] : Assigning multiple variables/properties/parameters/arguments at once.
- <code style="background-color: #1d76db; color: #ffffff;">.topic.spread</code>        [blue] : Expanding a collection into another.



# `.type`
The type of the issue.
- <code style="background-color: #0052cc; color: #ffffff;">.type.breaking</code>      [indigo] : A new feature or change in API that, if implemented, would break correctly functioning code. Major releases only.
- <code style="background-color: #0e8a16; color: #ffffff;">.type.feature</code>       [green]  : A non-breaking feature or addition to API. Major & minor releases only.
- <code style="background-color: #fbca04; color: #000000;">.type.maintenance</code>   [yellow] : Internal refactorings or improvements with no API changes. Major & minor releases only.
- <code style="background-color: #5319e7; color: #ffffff;">.type.documentation</code> [purple] : Documentation updates and typos. Major & minor releases only.
- <code style="background-color: #b60205; color: #ffffff;">.type.bug</code>           [red]    : A defect causing something to not work as intended. A fix could break current existing code, if that code exploits the bug (intentionally or otherwise). Major, minor, & patch releases.
- <code style="background-color: #d93f0b; color: #ffffff;">.type.security</code>      [orange] : A critical fix to an existing vulnerability. Major, minor, & patch releases.



# `.rank`
Priority of an issue.
- <code style="background-color: #e99695;">.rank.essential</code>   [light red]    : A necessity of the language. It could not function without it.
- <code style="background-color: #fef2c0;">.rank.valuable</code>    [light yellow] : A nonessential feature that should be included in the language. Without it, the language would survive but suffer.
- <code style="background-color: #c2e0c6;">.rank.helpful</code>     [light green]  : A useful feature that would be nice to have, but isn’t crucial. There can be sufficient work-arounds without it.
- <code style="background-color: #bfd4f2;">.rank.superfluous</code> [light indigo] : An unnecessary feature that does not add significant value. The level of effort outweighs the benefit.



# `.done`
Do not work any further on the issue.
- <code style="background-color: #cfd3d7; color: #000000;">.done.duplicate</code> [gray]  : The issue is a duplicate; another near-identical issue has already been submitted.
- <code style="background-color: #000000; color: #ffffff;">.done.outdated</code>  [black] : The issue is outdated and should no longer be referenced.
- <code style="background-color: #ffffff; color: #000000;">.done.wontfix</code>   [white] : No further work will be done on the issue, for any number of reasons:
	- the behavior is working as intended (not a bug)
	- the issue is out of scope or off-topic
	- there are significant constraints that block the issue from moving forward



# `.state`
Special states.
- <code style="background-color: #ff9300; color: #000000;">.state.wip</code>     [neon orange] : The issue/proposal is a work-in-progress. More information/finalizing is needed before any development work may be done.
- <code style="background-color: #ff2f92; color: #000000;">.state.blocked</code> [neon pink]   : The issue is waiting on something else before it can proceed.



# Other Labels
- <code style="background-color: #945200; color: #ffffff;">.question</code>         [brown] : A question for clarification or needing help. **Note:** Please consult Q&A sites such as [StackOverflow.com](https://stackoverflow.com) before asking here. Please *do not* open “my code isn’t working” issues here.
- <code style="background-color: #006b75; color: #ffffff;">.good-first-issue</code> [teal]  : A great example of a newcomer’s first submitted issue or PR.
