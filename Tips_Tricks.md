## 1. auto intent and backspace not working
in my vimrc, autointent is switched on by filetypes, if you want to decrease a intent by 'backspace',
unfortunately, you cann't do that, 

To indent the current line, or a visual block:

ctrl-t, ctrl-d  - indent current line forward, backwards 
                  (insert mode)
visual > or <   - indent block by sw (repeat with . )
To stop indenting when pasting with the mouse, add this to your .vimrc: