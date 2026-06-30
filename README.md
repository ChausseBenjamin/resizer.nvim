# Resizer

I've used [winresizer][1] for many years but decided to make my own version
since a few quirks felt counter productive to me:

- I don't want shortcuts to change the window focus, I just want to resize
- I don't like being stuck to a single resize value, I prefer having different
  mappings for coarse and precise increments.

This is why I made this.

## Configuration

```lua
-- Using nvim v0.12.0+
vim.pack.add({
    { src = 'git@github.com/ChausseBenjamin/resizer.nvim' }
})

local res = require('resizer')
res.setup({
	trigger = '<leader>r',
    -- the defaults hardcodes hi using: `{ fg = '#coffee' }`
    -- but you can remain theme-agnosting using the following:
	hi = { link = '@markup.strong' },
	keymaps = {
		['q'] = res.quit, -- (esc always works and can't be unset...)
        -- Coarse adjustments
		['h'] = function() res.left(10) end,
		['j'] = function() res.down(7) end,
		['k'] = function() res.up(7) end,
		['l'] = function() res.right(10) end,
        -- Fine adjustments
		['H'] = function() res.left(1) end,
		['J'] = function() res.down(1) end,
		['K'] = function() res.up(1) end,
		['L'] = function() res.right(1) end,
	},
})
```


[1]: https://github.com/simeji/winresizer
