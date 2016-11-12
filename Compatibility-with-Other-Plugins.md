
- [PHP (Vim plugin) + UltiSnips](#php-ultisnips)
- [SnipMate](#snipmate)
- [vim-peekabo](#peekabo)

### <a name="php-ultisnips"></a>PHP (Vim plugin) + UltiSnips

In some versions of Vim, there is a known compatibility issue between
PHP's `omnifunc` function and UltiSnips. The bug is hit by µcomplete
when

1. automatic completion is on;
2. the `'omni'` method is in your completion chain;
3. you try to move between the different parts of a snippet while
   expanding a snippet (and you discover that you can't).

There are two workarounds if you still want to use UltiSnips with PHP:

1. Remove `'omni'` from PHP's completion chain;
2. Disable automatic completion (and do not trigger completion during
   snippet expansion).

See also [this discussion](https://github.com/lifepillar/vim-mucomplete/issues/11).

### <a name="snipmate"></a>SnipMate

Use the following settings:

```vim
let g:snipMate['no_match_completion_feedkeys_chars'] = ''
let g:mucomplete#user_mappings = { 'snip' : "\<plug>snipMateShow" }
let g:mucomplete#chains = { 'default': ['snip', 'keyn'] } " For instance
" Define SnipMate's trigger as follows:
imap <expr> <c-j> (pumvisible() ? "\<c-y>" : "") . "\<plug>snipMateNextOrTrigger"
```

If you want to use `<tab>` to expand snippets, you have to either disable µcomplete's mappings:

```vim
let g:mucomplete#no_mappings = 1
```

or map the manual completion trigger to something else, e.g.,

```vim
imap <c-j> <plug>(MUcompleteFwd)
```

### <a name="peekabo"></a>vim-peekabo

To make it live peacefully with µcomplete, set:

```
let g:peekaboo_ins_prefix = '<c-x>'
```

Note that now you need to press `<c-x><c-r>` to view the registers.