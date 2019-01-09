Welcome to the hoon-mode.el wiki!

Right now, hoon-mode.el is targeted against an older version of Hoon, and we want to target modern hon. Here are things we want to get done.

- [ ] The regexps were designed to highlight old style molds, ie `{a/@ b/@ud}` syntax. They should be modified to work with `[a=@ b=@ud]` syntax, but they need to be contextual since that syntax is shared elsewhere.

- [ ] Indentation is often wrong.