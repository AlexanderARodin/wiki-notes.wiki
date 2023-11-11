1. ## File operations
   * :q			quit (fails if anything has changed)
   * :q!			quit without saving
   * :wq			write (save) and quit
   * :w			saving
   * :w!\<file>	input new file name and save to
   * :!<command>			input shell command
   * :r \<file> 	insert \<file> in the next line
   * :e \<file>	insert \<file> in the cursor pos
   * :tabe \<file>	open \<file> in new tab
   * :vsp/sp		vertical/horizontal split
   * :r!\<command>	do shell-command and insert output to editor
   * :bnext (or :bn)	go to next buffer
   * :bprev (of :bp)	go to previous buffer
   * :bd			delete a buffer (close a file)
   * :sp filename	Open a file in a new buffer and split window
   * c-ws		Split windows
   * c-ww		switch between windows
   * c-wq		Quit a window
   * c-wv		Split windows vertically


2. ## Navigation
   * hjkl			left/down/up/right
   * \<return>	line down
   * c-u/c-d		jump page up/down
   * gg			jump to begin
   * G			jump to last line beginig
   * H			jump to page head
   * :№			input line number to jump to
   * 0			jump to line first position
   * w/b			word forward/before (punctuation considered words)
   * W			jump by words (spaces separate words)
   * B			jump backward by words (no punctuation)
   * e			jump to end of words (punctuation considered words)
   * E			jump to end of words (no punctuation)
   * 0			start of line
   * ^			first non-blank character of line
   * $			end of line
   * G			Go To command (prefix with number

3. ## Searching
   * f/F?			forward/backward on char ?
   * t/T?			forward/backward till char ?
   * ;/,			forward/backward on\till next char ?
   * /pattern		search forward for pattern
   * ?pattern		search backward for pattern
   * \*			serach current word
   * n/N			search next/prev word


4. ## Editing
   * x/X			delete (cut) current character under/before cursor
   * dd			delete (cut) a line
   * dw			delete (cut) the current word

   * i/I			inplace inserting/form start pos
   * a/A			afterplace appending/from end pos
   * r			replace a symbol
   * R			edit in replace-mode
   * o			append new line and edit
   * O			insert new line befor and edit
   * v			visual (selection) mode
   * V			line visual (selection) mode
   * c-v			block visual (selection) mode
   * y			yank (copy)
   * p/P			put (paste) after/before cursor
   * d			delete (cut) selection
   * dd			delete line
   * u			undo
   * c-r			redo
   * .			redo last action



#### Two simple steps:
1. ## Movement/editing/writing Hotkeys:
   * ea			append at end of word
   * J			join line below to the current one
   * cc			change (replace) an entire line
   * cw			change (replace) to the end of word
   * c$			change (replace) to the end of line
   * s			delete character at cursor and subsitute text
   * S			delete line at cursor and substitute text (same as cc)
   * yy			yank (copy) a line
   * 2yy			yank 2 lines
   * yw			yank word
   * y$			yank to end of line
   * p			put (paste) the clipboard after cursor
   * P			put (paste) before cursor
