CodeMirror is hoping to participate in the 2014 Google Summer of Code.
These are ideas for projects that potential participants can tackle.

# Bidirectional text support

## Project: Fix cursor motion in line-wrapped right-to-left text

CodeMirror knows which text is right-to-left, and its algorithm for
knowing the relative placement of characters (used for things like
cursor motion, and for finding the character that corresponds to a
mouse click) takes this into account. But it currently assumes
stretches of right-to-left text are inverted entirely, whereas on
wrapped lines, the inversion is only per-line. Fixing this would be an
important step towards full bidi text support.

Expected results: In an editor with a long, wrapped line of Arabic or
Hebrew text, when the `rtlMoveVisually` option is enabled, pressing the
left arrow should cause the cursor to strictly move left-to-right,
top-to-bottom.

(Github: https://github.com/marijnh/CodeMirror/issues/1757)

Skill level: medium - high

Mentor: Marijn Haverbeke

## Project: Add support for setting `direction: rtl` on some lines in the editor.

When writing in a right-to-left script, paragraphs are typically
right-aligned. CodeMirror does not currently properly support
right-aligning its content. Part of this project will also be about
finding the right interface to support this. Experience with a
right-to-left script is required for this project.

Expected results: People writing Arabic or Hebrew feel at home in a
CodeMirror editor. I unfortunately do not know enough about these
scripts to precisely define what this entails.

Skill level: medium

Mentor: Marijn Haverbeke

# IME support

## Project: Better integration of IME

Many scripts use multi-keystroke text input. CodeMirror supports this,
but does not show the conventional underline under the text that's
being composed. It is probably possible, using the composition-related
events that the browser fires, to add this feature. A related project
is to make composition and undo/redo work together better.

Expected results: During composition, a fat underline appears under
the group of characters that is being composed.

Skill level: medium

Mentor: Marijn Haverbeke

(Github: https://github.com/marijnh/CodeMirror/issues/1513,
         https://github.com/marijnh/CodeMirror/issues/1524)

# Sublime Text bindings

There is a rough set of Sublime Text-style keybindings for CodeMirror in the version 4 branch (http://codemirror.net/4/demo/sublime.html). We will need an experienced Sublime Text user to complete them, and fix the existing ones that don't properly follow ST's (occasionally odd) behavior.

Skill level: medium

Mentor: Marijn Haverbeke

# VIM bindings

Due to the modular and orthogonal nature of the vim bindings, most of the ideas listed here should take only several days to a few weeks to implement. Students are encouraged to expand upon the ideas, or better, to propose their own projects. Students can also choose to combine the smaller projects.

## Medium Project: Implement VIM script support in VIM mode (Chrome extensions)

VIM supports a scripting language called vim script that can be used to extend vim with new functionality. VIM users typically have a .vimrc that contains vimscript customizations, and not being able to load such customizations is a big limitation for the current CodeMirror keymap.  It would be great if the vim mode could support the same language, so that the effort people have made to develop such scripts for real VIM can eventually be leveraged in CodeMirror.  You would start with implementing a chrome extension that is able to store a vim script in local data using the chrome storage API. The chrome extension would then parse the script and call API methods on CodeMirror, which you may also have to implement.

Expected results: Be able to load a very basic vim script. Should at least be able to be parse two :set commands for configuring the editor as a proof of concept. Once that is done, a good next step would be to implement the "source" command, which would take as an argument an arbitrary URL instead of a file (as it would in real VIM).  Delivering these initial commands to the CodeMirror API will be the kernel around which we start implementing more and more of vim script, with the end goal being full compliance. Bonus for implementing additional functionality.

Skill level: medium

Mentor: Yunchi Luo, Travis Heppe

## Medium Project: Implement an options system for the VIM keymap

Desktop VIM has a powerful script-based configuration system for
customizing the editor. The VIM keymaps currently lacks any
configuration system. CodeMirror has an option system that supports only
global settings, but not buffer or filetype specific options. Your task
would be to create a VIM mode option system that would support
global, buffer-specific, and filetype specific options, and then
continuing on to integrate VIM options for existing commands.

This project has a good ramp up for someone less experienced with javascript or vim.

Expected results: The user should be able to configure the vim keymap
via ex mode or programmatically, and have options matching real VIM
for existing commands. The most commonly options that can be modified using `set` in
vim should be configurable using the options system.  In a quick survey of vi users, these are the commands that people seem to be relying on (in alphabetical order): autoindent, backspace, colorscheme, expandtab, formatoptions (c,r, and o), hlsearch, incsearch, ignorecase, paste, readonly, shiftwidth, showmatch, showmode, syntax, tabstop, textwidth.  The targets should be some subset of those.

Skill level: low - medium

Mentor: Yunchi Luo, Travis Heppe

## Small Project: Visual mode rewrite

VIM supports a visual mode where the user can select text and perform operations on the entire block of text. CodeMirror's VIM implementation has support for visual mode, but it's behavior is either wrong or buggy for many actions. It also lacks support for blockwise visual mode.

Expected results: Keys that map to existing normal mode commands that have insert mode versions should work as in real VIM. Ctrl-V should put VIM into blockwise visual mode, and commands should operate on the selected range.

Skill level: medium

Mentor: Yunchi Luo, Travis Heppe

## Small Project: Ex command and search history

VIM maintains a history of previously used searches and ex commands that the user can display with `:his` or navigate by pressing the up arrow. The student would implement history in CodeMirror's VIM keymap.

Expected results: Pressing up in the search or ex prompt should populate the prompt with the previous search or ex command. The last search/command should be saved in their respective registers and be repeatable.

Skill level: low

Mentor: Yunchi Luo, Travis Heppe

## Small Project: Implement advanced text object support in the VIM keymap

VIM allows the user to perform editing operations on higher level
contexts such as words, sentences, paragraphs, and
programming-language specific contexts like quotes, code blocks, etc.
The VIM keymap has some support for words and codeblocks, but the
functionality is buggy and rather rudimentary. Your task would be to
improve fidelity of text objects w.r.t real VIM, add support for
repeat, and implement sentence, paragraph, and missing programming
text objects.

Expected results: All text objects should be repeatable by specifying
a count. Word, sentence, paragraph, section, and code block objects
should all behave as in real VIM

Skill level: medium

Mentor: Yunchi Luo, Travis Heppe