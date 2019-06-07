## Locus highlight in VIM

Add the following line to the `~/.vimrc` file:

```
#!vim
autocmd BufNewFile,BufRead *.locus   set syntax=locus
```

And create a file with the following code named `locus.vim` inside the directory `~/.vim/syntax`.

```
#!vim

" Quit when a (custom) syntax file was already loaded
if exists("b:current_syntax")
  finish
endif

" A bunch of useful Go keywords
syn keyword  locusStatement CodeReg enum poweroftwo integer permutation seq str print len
syn keyword  locusStatement Search
syn keyword  locusStatement OptSeq
syn keyword  locusStatement return

syn keyword  locusClause      import
syn keyword  locusConditional if else elif OR for
syn keyword  locusBranch      break
syn keyword  locusBranch      continue
syn keyword  locusType        dict
syn keyword  locusBoolean     True False

syn keyword  locusTodo        contained TODO FIXME XXX
syn match    locusLineComment "#.*" contains=@Spell,locusTodo

syn region   locusString         start=+L\="+ skip=+\\\\\|\\"+ end=+"+ contains=@Spell

hi def link locusStatement     Statement
hi def link locusClause        Preproc
hi def link locusConditional   Conditional
hi def link locusBranch        Conditional
hi def link locusBoolean       Boolean
hi def link locusTodo          Todo
hi def link locusLineComment   Comment
hi def link locusString        String

let b:current_syntax = "locus"
```