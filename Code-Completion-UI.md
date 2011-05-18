Our UI for code completion should follow the principle of "least annoyance". Some thoughts:

1. Moving the mouse over the code completion window should reduce its window's opacity, or hide it completely. We want people to be able to click under it, since nobody *ever* uses their mouse to click on code completion results.

2. IMO the enter/return key is more useful for inserting newlines than it is as a confirm button for code completion. Perhaps just use `[tab]` to confirm code completion, and have `[return]` insert newlines by default (with a preference to make it do the same thing as `[tab]`). Could also make `[cmd][return]` do something.