Here is a small overview on our naming convention. Older code fragments of the repository don't respect it yet.

Type 			|Format					|Example1		|Example2
-----------------	| ------------------------------	|------------------	| ---------------
**Functions and methods**|camelCase 				|toggleChecked		|hasRoleUser
**Handlebars.Helper**	|camelCase
**Messageformat-keys** 	|context.nearerContext.shortenedText	|		|
**CSS-Class**		|underline				|event_detail_descr	|kiosk_events_ongoing
**CSS-Class for event-handlers**|hyphen in front and camelCase	|class="button -deleteComment"		|

- Indent using tabs.
- Use feature-branches, develop new features in dedicated branches.
- No commenting of code, delete it, we have version-control.
- Use descriptive variable-names and explain non-obvious code with comments.
- no TODO/FIXME-comments make issues instead
- don't hesitate to create issues if you see things that should be done or discussed.