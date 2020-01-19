# Set up Vim
To complete prose, such as that in text files, by dictionary completion, set

```vim
  setlocal dictionary+=spell
  setlocal complete+=k
```

# Set up Mucomplete

Configure mucomplete by

```vim
let g:mucomplete#chains = {
                  \ 'default':    ['file', 'keyn', 'omni', 'user', 'defs', 'incl', 'c-n', 'uspl'],
                  \ 'vim':        ['file', 'keyn', 'cmd',  'omni', 'user', 'c-n', 'uspl'],
                  \ 'text':       ['file', 'c-n',  'uspl', 'omni', 'user'],
                  \ }
```

and likewise for other prose file types, such as `mail`, `gitcommit`, `markdown` or `tex` in addition to `text`.

To correct misspelled words on completing by mucomplete, try

```vim
let g:mucomplete#can_complete = {}
let g:mucomplete#can_complete.default = {
        \     'c-n' : { t -> t =~# '\v\k{2,}$' },
        \     'uspl': { t -> t =~# '\v\k{3,}$' && &l:spell && !empty(&l:spelllang) },
        \ }
```

# Hints

- to ensure that common words are suggested first when completing, install [complete-common-words.vim](https://github.com/Konfekt/complete-common-words.vim)
- to automatically detect `spelllang`, try [vim-DetectSpellLang](https://github.com/Konfekt/vim-DetectSpellLang) and hook into the `DetectSpellLangUpdate` event for further setup.
