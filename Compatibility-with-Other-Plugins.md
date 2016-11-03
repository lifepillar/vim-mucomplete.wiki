## Plugins with some compatibility issues


### PHP (Vim plugin) + UltiSnips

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

### vim-peekabo

To make it live peacefully with µcomplete, set:

```
let g:peekaboo_ins_prefix = '<c-x>'
```

Note that now you need to press `<c-x><c-r>` to view the registers.