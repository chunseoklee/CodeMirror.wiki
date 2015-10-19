This is a list of useful CodeMirror-related code hosted in other places. Feel free to add your project, or a project you found that seems relevant.

## Completion

### [CodeMirror-XQuery](https://github.com/angelozerr/CodeMirror-XQuery)

**CodeMirror-XQuery** is an extension of CodeMirror to provide usefull features for 
XQuery editor like ([XQuery syntax errors](https://github.com/angelozerr/CodeMirror-XQuery/wiki/Syntax-Errors), [XQuery Completion](https://github.com/angelozerr/CodeMirror-XQuery/wiki/Completion), etc). It provides too generic addon that you can use it with any mode like :  

* [Remoting linting](https://github.com/angelozerr/CodeMirror-XQuery/wiki/Syntax-Errors) with Ajax jQuery.
* [Status lint](https://github.com/angelozerr/CodeMirror-XQuery/wiki/Syntax-Errors).
* Advanced completion : 
 * [Completion with Templates](https://github.com/angelozerr/CodeMirror-XQuery/wiki/Completion-with-Templates) like Eclipse completion template.
 * [Context information](https://github.com/angelozerr/CodeMirror-XQuery/wiki/Completion-Context-Information) which displays in a popup contextual infopops information (description about the function,etc) that is related to the selected completion item.
* [Code Folding](https://github.com/angelozerr/CodeMirror-XQuery/wiki/Code-Folding)

### [Emmet](http://emmet.io)

A form of clever completion to efficiently write HTML & CSS.

### [xsd2codemirror](http://q42jaap.github.io/xsd2codemirror/)

Convert XSD XML schema to the format understood by CodeMirror's [XML completer](http://codemirror.net/demo/xmlcomplete.html).

## Highlighting / Extra Modes

### [codemirror-grammar](https://github.com/foo123/codemirror-grammar) 

Transform a grammar-specification in `JSON` format into a CodeMirror syntax-highlight parser (mode).

* A `Grammar` can extend other `Grammars` (arbitrary `variations` and `dialects` can be handled easily)
* `Grammar` includes: `Style Model`, `Lex Model` and `Syntax Model` (optional)
* `Grammar` specification can be minimal
* `Grammar.Syntax Model` can support **lint-like syntax-annotation** functionality to detect possible syntax errors and display appropriate (user-defined) error messages
* `Grammar.Syntax Model` can be specified using [`PEG`](https://en.wikipedia.org/wiki/Parsing_expression_grammar)-like notation or [`BNF`](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_Form)-like notation
* Generated highlight modes can support **toggle comments** and **keyword autocompletion** functionality if defined in the grammar


## Integration with other software

### [QuatraTeX](https://tex.tetragy.com/node/1) 

a web-based collaborative LaTeX editor/compiler featuring file uploads, group permissions, and diff.

### [CodeYourCloud](https://codeyourcloud.com/about)

An in-browser code editor for Google Drive. Uses CodeMirror for the editor itself.

### [Crudzilla Web Application Builder](http://www.crudzilla.com)

A browser based developer product that uses CodeMirror.

### [deck.js-codemirror](https://github.com/iros/deck.js-codemirror)

Integration with the `deck.js` slide deck system.

### [codemirror-rails](https://github.com/fixlr/codemirror-rails)

Ruby gem for adding CodeMirror to a Rails app.

### [django-codemirror-widget](https://github.com/lambdalisue/django-codemirror-widget)

Django integration.

### [CodeMirror for TinyMCE 4](http://www.avoid.org/codemirror-for-tinymce4/)

### [CodeMirror for CKEditor](https://github.com/w8tcha/CKEditor-CodeMirror-Plugin/)

### [Magento Advanced HTML Editor](http://www.magentocommerce.com/magento-connect/advanced-html-editor.html)
A Magento extension that leverages CodeMirror (and most of the available addons) to provide a powerful source editor with IDE-like features that'll make it much easier to write clean markup for CMS pages, static blocks and email templates.

### Tiki Wiki CMS Groupware

Since Tiki 7.0: http://doc.tiki.org/Syntax+Highlighter

### [CodeMirror for PmWiki](http://www.pmwiki.org/wiki/Cookbook/CodeMirror)

The recipe provides the CodeMirror JavaScript text editor component to PmWiki, enabling both:

 - An enhanced page editing experience with pmwiki syntax highlighting, line numbers and line wrapping,
 - A generic syntax highlighting renderer for your source code excerpts. 

## Interface

### [SimpleMDE](https://github.com/NextStepWebs/simplemde-markdown-editor)

Markdown editor using CodeMirror with toolbar buttons, autosave, spellcheck, preview mode, etc added.

### [CodeMirror-ui](https://github.com/jagthedrummer/codemirror-ui)

Adds a button bar above a CodeMirror instance.

## Linting

### [asm.js-lint](https://github.com/brettz9/asm.js-lint)

Provide asm.js linting to CodeMirror.

### [codemirror-gherkin-linter](https://github.com/wimpheling/codemirror-gherkin-linter)

Provide gherkin linting to CodeMirror.
## Misc

### [CodeMirror-themes](http://mkaminsky11.github.io/codemirror-themes/)

An web interface for making CodeMirror themes.

### [CodeMirror-movie](http://emmet.io/blog/codemirror-movie/)

Scripting CodeMirror for editing demos.

### [ace2cm](https://github.com/espadrine/ace2cm)

Convert Ace highlight rules to the CodeMirror format.

### [mrdoob approves](https://github.com/zz85/mrdoobapproves)

Javascript code style checker/validator/formatter/editor/tool. Integrates a node-jscs and a merge plugin 