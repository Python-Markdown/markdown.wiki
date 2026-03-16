These extensions have been developed by various people who have made them available to the public. The Python-Markdown team does __not__ endorse or offer any support for these extensions. Please see the individual developer of each extension for support.

__If you write an extension, please add it to this list.__

## Math / LaTeX
* [md4mathjax](https://github.com/a358003542/md4mathjax) Add mathjax.js support the markdown output, In a very simple straight way.
* [mdx_math](https://gist.github.com/1886026) Creates, saves and embeds images from LaTeX code in `<math></math>` tags.
* [Markdown-LaTeX](https://github.com/justinvh/Markdown-LaTeX) Adds inline LaTeX support without the need for external images.
* [Markdown-KaTeX](https://gitlab.com/mbarkhau/markdown-katex) Adds support for [KaTeX](https://katex.org) using [Gitlab style syntax](https://gitlab.com/snippets/1857641).
* [markdown-katex-rs](https://github.com/InCogNiTo124/markdown-katex-rs) Rust reimplementation of Markdown-KaTeX
* <s>[markdown2latex](https://github.com/senft/Scribber/blob/master/mdx_latex.py)</s> ([PyPI](https://pypi.python.org/pypi/markdown2latex/1.2)) Selects LaTeX instead of HTML as output format.
* [asciimathml](http://github.com/favalex/python-asciimathml) Converts AsciiMathML in markdown to presentational MathML in the HTML output.
* [python-markdown-math](https://github.com/mitya57/python-markdown-math) ([PyPI](https://pypi.python.org/pypi/python-markdown-math)) The standalone math extension from PyMarkups library, using MathJax.
* [markdown-simplechem](https://github.com/dmishin/markdown-simplechem) Smart formatter for chemical equations, eliminating need for special markup in most cases. Automatically detects when number is subscript or not.
* [L2M4M](https://gitlab.com/parcifal/l2m4m) ([PyPI](https://pypi.org/project/L2M4M/)) Extends Markdown to convert LaTeX math expressions to MathML for seamless mathematical notation rendering.

## Additional Tags
* [DjangoStaticTag](https://bitbucket.org/melvinkcx/markdown-extension-django-static-image) Convert image tag source to {% 'static' <your_source> %} 
* [Icons](https://github.com/MadLittleMods/markdown-icons) Easily display icon fonts in markdown: `&icon-html5;`
* [Superscript](https://github.com/jambonrose/markdown_superscript_extension) ([PyPI](https://pypi.python.org/pypi/MarkdownSuperscript)) Superscripts text between `^` symbols
* [Subscript](https://github.com/jambonrose/markdown_subscript_extension) ([PyPI](https://pypi.python.org/pypi/MarkdownSubscript)) Subscripts text between `~` symbols
* [markdown_sub_sup](https://github.com/alberic89/markdown_sub_sup) ([PyPI](https://pypi.org/project/markdown-sub-sup/)) as superscript and subscript, but compatible with the 3.4 version of python markdown.
* [cite](https://github.com/aleray/mdx_cite) ([PyPI](http://pypi.python.org/pypi/mdx_cite)) Adds support for the `<cite>` tag.
  * [updated version](https://github.com/triopter/mdx-3-cite) compatible with v3
* [mdx_convo](https://github.com/oliverfields/mdx_convo) markup message conversations
* [KBD Extension](https://github.com/RickTalken/kbdextension) ([PyPI](https://pypi.org/project/kbdextension)) Adds support for the `<kbd>` tag.
* [markdown-del-ins](https://github.com/honzajavorek/markdown-del-ins) ([PyPI](https://pypi.org/project/markdown-del-ins/)) Add support for `<del>` and `<ins>` tags
* [markdown-emdash](https://github.com/czue/markdown-emdash) ([PyPI](https://pypi.python.org/pypi/markdown-emdash/)) Replace all triple dashes (`---`) with em-dashes (`&mdash;`)
* <s>[PyEmbed](http://pyembed.github.io/usage/markdown/) ([PyPI](http://pypi.python.org/pypi/pyembed-markdown)) Simple content embedding using oEmbed.</s> Archived, currently non-functional. Not compatible with Python-Markdown 3.4.
* [python-markdown-qrcode](https://github.com/airtonix/python-markdown-qrcode) encodes strings between `[-[` and `]-]` as QR codes and embeds those.
* [semanticwikilinks](https://github.com/aleray/mdx_semanticwikilinks) ([PyPI](http://pypi.python.org/pypi/mdx_semanticwikilinks)) Add support for semantic (wiki)links (RDFa).
* [mdx_wikilink_plus](https://github.com/neurobin/mdx_wikilink_plus) ([PyPI](https://pypi.org/project/mdx-wikilink-plus/)) Converts wikilinks (`[[wikilink]]`) to relative links. Absolute links are kept as is (with an automatic label made from the file path part in the URL if label is not given explicitly)
* [semanticdata](https://github.com/aleray/mdx_semanticdata) ([PyPI](http://pypi.python.org/pypi/mdx_semanticdata)) Add support for semantic data (RDFa).
* [Grid Tables](https://github.com/smartboyathome/Markdown-GridTables/) Adds grid table support (as seen in reStructuredText) to Markdown.
  * [Markdown Grid Tables](https://gitlab.com/WillDaSilva/markdown_grid_tables) ([PyPI](https://pypi.org/project/markdown-grid-tables/0.4.0/)) A fork of the above one, under maintenance.
* [mkdcomments](https://github.com/ryneeverett/python-markdown-comments) Removes triple-dashed html comments (`<!---comment-->`) in preprocessing.
* [checklist](https://github.com/FND/markdown-checklist) Adds GitHub-style task lists with checkboxes
* [Markdown-Bugzilla-Extension](https://github.com/atodorov/Markdown-Bugzilla-Extension) Adds shortcut links to bugs in Bugzilla using `[bz#123]` or `[rhbz#456]`
* [MarkdownBlankLine](https://github.com/ribalba/markdown.blankline) ([PyPI](https://pypi.python.org/pypi/MarkdownBlankLine/)) A markdown extension that enables you to add blank lines
* [MarkdownHighlight](https://github.com/ribalba/markdown.highlight) ([PyPI](https://pypi.python.org/pypi/MarkdownHighlight/)) Use "???something???" to create `<mark>something</mark>`
* [markdown_mark](https://github.com/alberic89/markdown_mark) ([PyPI](https://pypi.org/project/markdown-mark/)) Use "==text==" or "???text???" to create `<mark>text</mark>`
* [markdown-tweetable](https://github.com/max-arnold/markdown-tweetable) ([PyPI](https://pypi.python.org/pypi/markdown-tweetable/)) Embed tweetable quotes into your blog posts
* [mdx_unimoji](https://github.com/kernc/mdx_unimoji) replaces common text smileys (like `;)`) with their Unicode emoji emoticons () that on some platforms automagically render in nice colors (:wink:; provided a suitable font is available).
* [markdown-magic](https://github.com/RadhikaG/markdown-magic) ([PyPI](https://pypi.python.org/pypi/markdown-magic)) Autocreates memes and finds the best-fitting gifs for your posts using Markdown.
* [mdx-google-map](https://github.com/tictocs/markdown-google-map) ([PyPI](https://pypi.python.org/pypi/mdx-google-map)) Creates embedded Google map centered with a pin on the given location.
* [mdx-map](https://github.com/oliverfields/mdx-map) Embedded OpenStreetmap/Leaflet map. Annotate with markers and gpx routes
* [ocxsect](https://github.com/philbarker/ocxsect) ([PyPI](https://pypi.org/project/ocxsect/)) Adds semantic HTML5 sectioning elements into the generated html, e.g. `~~S section 1~~` becomes `<section id="section1">`.
* [prependnewline](https://gitlab.com/ayblaq/prependnewline) ([PyPI](https://pypi.org/project/prependnewline)) Prepends new line to all lists that exists in the markdown document.
* [mdx_gh_links](https://github.com/Python-Markdown/github-links) Adds support for shorthand links to GitHub users (`@mention`) , repositories, issues (`#123`) and commits.
* [mdx_gitlab_links](https://github.com/tahv/gitlab-links) ([PyPI](https://pypi.org/project/mdx-gitlab-links/)) Adds support for GitLab references.
* [pm_attr_list](https://github.com/paulmelis/pm_attr_list) An alternative to the built-in `attr_list` to allow setting attributes on
implied elements, such as lists (`<ol>`, `<ul>`, `<dl>`) and tables (`<table>`).
* [addcode](https://github.com/letchap/markdown-addcode) A Python Markdown extension to add code from an existing code file into a blockcode
* [Bootstrap4Markdown](https://github.com/waylan/bootstrap4markdown.py) A Python-Markdown extension which provides a simple syntax for including Bootstrap objects within a Markdown document.
* [markdown-gfm-admonition](https://github.com/dahlia/markdown-gfm-admonition) ([PyPI](https://pypi.org/project/markdown-gfm-admonition/)) Enables the [admonition syntax of GFM](https://github.com/orgs/community/discussions/16925)
* [markdown-underline](https://github.com/becksta-dev/markdown-underline) ([PyPI](https://pypi.org/project/markdown-underline/)) use ++text++ syntax to get underlined text (`<u>text</u>`)
* [markdown-hashtag](https://github.com/becksta-dev/markdown-hashtag) ([PyPI](https://pypi.org/project/markdown-hashtag/)) Extension for Python-Markdown to parse a hashtag (e.g. #Python) into a user-defined URL

## URL conversion
* [markdown-urlize](http://github.com/r0wb0t/markdown-urlize) Liberal url-to-link conversion
* [Mdx Linkify](https://github.com/daGrevis/mdx_linkify) Converts links to HTML anchors using Bleach instead of regexes,
* [markdown-urlify](https://github.com/selcuk/markdown-urlify) Extension that turns URLs in the text to clickable links
* [markdown-md2html_links](https://github.com/ricmua/markdown-md2html_links): Replaces ``.md`` file extensions with ``.html`` extensions in links. Useful for trees of Markdown documents with internal links ([Issue 1094](https://github.com/Python-Markdown/markdown/issues/1094)).

## Generic / Structure
* figures/images/captions
  * [caption](https://github.com/flywire/caption) – manages captions by applying style and auto-numbering to figure content.
  * [markdown-captions](http://github.com/evidlo/markdown_captions) - converts images with alt text to `<figure>` with `<figcaption>`
  * [markdown-figcap](https://github.com/funk1d/markdown-figcap) ([PyPI](https://pypi.org/project/markdown-figcap/)) Handle `<figure>` and `<figcaption>`.
  * [figureAltCaption](https://github.com/jdittrich/figureAltCaption) – Generates a Figure Caption for each Image which stands alone in a paragraph based on its alt-Text – like [pandoc’s handling of images/figures](http://pandoc.org/README.html#extension-implicit_figures)
  * [yafg](https://git.sr.ht/~ferruck/yafg) ([PyPI](https://pypi.org/project/yafg/)) – Generates a `<figure>` with a `<figcaption>` originating from the image's `title` attribute.
  * [markdown-image-titles](https://github.com/wilhelmer/markdown-image-titles) – Adds titles to Markdown images. The title text is taken from the alt text of the image.
  * [iSVG](https://gitlab.com/parcifal/isvg) ([PyPI](https://pypi.org/project/iSVG/)) - Enables inline embedding of local SVG files directly into rendered HTML.
* spans
  * [markdown-span-attr](https://github.com/frammenti/markdown-span-attr) ([PyPI](https://pypi.org/project/markdown-span-attr/)) Add spans with attributes `[content]{.class}`
  * [custom-span-class](https://github.com/exaroth/mdx_custom_span_class) ([Updated version](https://github.com/wilhelmer/mdx_custom_span_class))- easily wrap text with `<span>` containing custom class.
* [smartypants](https://bitbucket.org/jeunice/mdx_smartypants) Typographic Characters etc.
* [markdown-typografix](http://code.google.com/p/markdown-typografix/)  Typographic Characters etc.
* [mdx_titlecase](https://github.com/kdeldycke/mdx_titlecase) Apply proper casing to all titles.
* ~~[markdown-downheader](http://code.google.com/p/markdown-downheader/)~~ Not compatible with Python-Markdown 3.4
* ~~[mdx_downheader](https://github.com/cprieto/mdx_downheader) [(PyPI)](https://pypi.python.org/pypi/markdown-downheader) Downgrade HTML headers, for example, transforms h1 headers to h2~~ Not compatible with Python-Markdown 3.4
* [outline](https://github.com/aleray/mdx_outline) ([PyPI](http://pypi.python.org/pypi/mdx_outline)) Wrap Document in `<section>` tags based on a hierarchy of header tags.
* [xhtml_wrap](https://bitbucket.org/paulprovost/xhtml_wrap)
* [RSS](https://gist.github.com/waylan/4773365) (previous shipped with Python-Markdown before version 3.0)
* [lead-trail](https://github.com/hdra/mdx-lead-trail) Add identifying class name to the first and last element of the document.
* [newtab](https://github.com/Undeterminant/markdown-newtab) Adds target="_blank" to links
* [markdown_link_attr_modifier](https://github.com/Phuker/markdown_link_attr_modifier) Modify attributes of all generated `<a>` link tags. Add `target="_blank"` or any other custom attributes. Python-Markdown 3.x supported.
* [python-markdown-yaml-meta-data](http://github.com/teoric/python-markdown-yaml-meta-data) Use YAML meta data, like pandoc
* [python-markdown-full-yaml-metadata](https://github.com/sivakov512/python-markdown-full-yaml-metadata) Use YAML meta data with all YAML features
* [markdown-graphviz-svg](https://github.com/Tanami/markdown-graphviz-svg) Renders `{% dot ...`-style Graphviz code blocks as inline SVGs
* [plantuml-markdown](https://github.com/mikitex70/plantuml-markdown) Adds the possibility to integrate [PlantUML diagrams](http://plantuml.sourceforge.net)
* [Markdown-Include](https://github.com/cmacmackin/markdown-include) 
([PyPI](https://pypi.python.org/pypi/markdown-include)) Provides syntax which will include the contents of other files 
* [mdx_include](https://github.com/neurobin/mdx_include) ([PyPI](https://pypi.org/project/mdx-include/)) Provides syntax to include local or remote files at arbitrary positions.
* [markdown-include-line](https://github.com/simonrenger/markdown-include-lines) Provides syntax to include lines of code from files into your document.
* [Table cell and row spans](https://github.com/Neepawa/cell_row_span) Provides spanned cells and columns in tables. Works with Python Markdown versions 2.6 and 3 under both Python 2 and Python 3.
* [mdx_spantables](https://github.com/Griffon26/mdx_spantables) Provides spanned table columns and rows. Works with Python Markdown 2.6; fails with ImportError on Python Markdown 3.
* [MD-Environ](https://github.com/cmacmackin/md-environ) 
([PyPI](https://pypi.python.org/pypi/md-environ)) Provides syntax which allows environment variables to be inserted into the text.
* [sections](https://github.com/jessedhillon/mdx_sections) Embeds document in a hierarchy of `div` tags derived from the levels of headings. (Superseded by `outline`.)
* [pinyin_markdown](https://github.com/bcaller/pinyin_markdown)
([PyPI](https://pypi.python.org/pypi/pinyin_markdown/0.8.1)) Type Chinese pinyin with tone numbers (pin1yin1), and have them converted to beautiful accented pīnyīn.
* [markdown-i18n](https://github.com/gisce/markdown-i18n) i18n extension for Python Markdown
* ~~[markdown-blockdiag](https://github.com/gisce/markdown-blockdiag) [Blockdiag](http://blockdiag.com/en/blockdiag/index.html) extension for Python Markdown~~ Not compatible with Python-Markdown 3.4
* [markdown-aafigure](https://github.com/mbarkhau/markdown-aafigure) [aafigure](https://aafigure.readthedocs.io/en/latest/) extension for Python Markdown
* [markdown-svgbob](https://github.com/mbarkhau/markdown-svgbob) [svgbob](https://github.com/ivanceras/svgbob) extension for Python Markdown
* [doctor_leipzig](https://github.com/parryc/doctor_leipzig) ([PyPI](https://pypi.python.org/pypi?name=doctor_leipzig&version=1.1&:action=display)) extension for adding Leipzig/interlinear glosses
* [mdx_better_lists](https://github.com/JimmyOei/mdx_better_lists) ([PyPI](https://pypi.org/project/mdx-better-lists/)) provides more intuitive list behavior and control over list-rendering.
* [mdx_truly_sane_lists](https://github.com/radude/mdx_truly_sane_lists) ([PyPI](https://pypi.python.org/pypi/mdx-truly-sane-lists)) makes lists truly sane. Custom indents for nested lists and fix for messy linebreaks and paragraphs between lists.
* [markdown-headdown](https://github.com/SaschaCowley/Markdown-Headdown) ([PyPI](https://pypi.org/project/markdown-headdown)) Demote headings by a customisable number of levels.
* [markdown-cjk-spacing](https://github.com/EloiseSeverin/markdown_cjk_spacing)
  Insert a space between Chinese / Japanese / Korean and English words, to display beautifully.
* [markdown-markup-emoji](https://github.com/EloiseSeverin/markdown_markup_emoji)
  Markup of Emoji in the markdown document.
* [markdown-autodirection](https://github.com/aliva/python-markdown-autodirection)
  Adds `dir="auto"` attribute to paragraphs, This will help browser to set text direction based on the content of each paragraph
* [mkpatcher](https://github.com/ofek/mkpatcher)
  Allows arbitrary scripts to modify input files. Especially useful for MkDocs.
* [mdform](https://github.com/hgrecco/mdform)
  Transform a markdown document into a Jinja2 Template and WTForm class.
* [CustomBlocks](https://vokimon.github.io/markdown-customblocks) ([PyPI](https://pypi.org/project/markdown-customblocks)) :
  A common markup for parametrizable and nestable components that can be extended by defining a Python function. Includes examples for div container, admonition, figure, map, linkcard, youtube, vimeo, twitter, facebook, instagram, goteo and verkami.
* [LeidenMark](https://github.com/andredelft/leidenmark) ([PyPI](https://pypi.org/project/leidenmark)): for converting [Leiden+ epigraphic text](http://papyri.info/docs/leiden_plus) to TEI Epidoc XML.
* [ToTEI](https://github.com/andredelft/dh-utils#convert-markdown-to-tei) ([PyPI](https://pypi.org/project/dh-utils)): Convert generic markdown snippets to TEI XML (consists of a single postprocessor that transforms the HTML output).
* [mdx_breakless_lists](https://github.com/adamb70/mdx-breakless-lists) ([PyPI](https://pypi.org/project/mdx-breakless-lists/)): Allow lists to be rendered directly below paragraphs without a line break.
* [citeurl](https://github.com/raindrum/citeurl) ([PyPI](https://pypi.org/project/citeurl/)): An extensible framework to detect legal citations and insert relevant hyperlinks.
* [md-mermaid](https://github.com/oruelle/md_mermaid) ([PyPI](https://pypi.org/project/md-mermaid/)): mermaid extension to add support for [mermaid graph](https://mermaid-js.github.io/) inside markdown file (Flowchart, Sequence diagram, Class Diagram, State Diagram, Entity Relationship Diagram, User Journey, Gantt, Pie Chart, Requirement Diagram)
* [citeproc-markdown](https://github.com/andredelft/citeproc-markdown) ([PyPI](https://pypi.org/project/citeproc-markdown/)): A citeproc extension to render bibliographies.
* [plain-text](https://github.com/kostyachum/python-markdown-plain-text): Plain text serializer
* [mdx_tableau](https://github.com/pragdave/mdx_tableau): Table markup with row and column spans, per-cell formatting, optional or multiple headers, ….
* [markdown-kroki](https://github.com/hkato/markdown-kroki) ([PyPI](https://pypi.org/project/markdown-kroki/)): Adds support for various diagrams (PlantUML, Mermaid, etc.) using the [Kroki](https://kroki.io/) server.
* [markdown-mermaid-cli](https://github.com/hkato/markdown-mermaid-cli) ([PyPI](https://pypi.org/project/markdown-mermaid-cli/)): Adds support for Mermaid diagrams using [Mermaid-CLI](https://github.com/mermaid-js/mermaid-cli).
* [markdown-hide-code](https://github.com/staadecker/markdown-hide-code) ([PyPi](https://pypi.org/project/markdown-hide-code/)): Hide code blocks marked with `hide` from markdown output. Useful for including tests directly in your documentation. Compatible with `mkdocs`.

## Bundles
* [PyMdown Extensions](https://github.com/facelessuser/pymdown-extensions) ([PyPI](https://pypi.python.org/pypi/pymdown-extensions)): A collection of Python Markdown extensions.  Mix and match what you like.

    - [arithmatex](http://facelessuser.github.io/pymdown-extensions/extensions/arithmatex/) Preserves inline and block Tex for use with MathJax.
    - [b64](http://facelessuser.github.io/pymdown-extensions/extensions/b64/) Embed local images by encoding them with base64.
    - [betterem](http://facelessuser.github.io/pymdown-extensions/extensions/betterem/) A slightly different approach to emphasis.
    - [caret](http://facelessuser.github.io/pymdown-extensions/extensions/caret/) Add support for `insert` and `superscript` tags. Syntax is built around `^`.
    - [critic](http://facelessuser.github.io/pymdown-extensions/extensions/critic/) Accept, reject, or view (view is very limited) CriticMarkup syntax.
    - [emoji](http://facelessuser.github.io/pymdown-extensions/extensions/emoji/) Add support for inserting emojis (or html linked to either images on a CDN or local) via `:shortnames:`.  Supports Gemoji short name index, and emojione out of the box.
    - [escapeall](http://facelessuser.github.io/pymdown-extensions/extensions/escapeall/) Changes escape (`\`) so that it escapes everything so you don't have to remember what it escapes (especially if an extension appends escapes).
    - [extra](http://facelessuser.github.io/pymdown-extensions/extensions/extra/) Alternative extra module that replaces `fenced_code` with `superfences` and `smart_strong` with `betterem`.
    - [extrarawhtml](http://facelessuser.github.io/pymdown-extensions/extensions/extrarawhtml/) A wrapper that splits out raw HTML parser from Python Markdown's extra module.  Great if you don't want to enable all of extra.
    - ~~[github](http://facelessuser.github.io/pymdown-extensions/extensions/github/) A convenience extension that loads up a specific set of extensions to give a GFM feel.~~ This has been [deprecated](https://github.com/facelessuser/pymdown-extensions/issues/159) since Nov 2017
    - [magiclink](http://facelessuser.github.io/pymdown-extensions/extensions/magiclink/) Auto-link email and http addresses.
    - [mark](http://facelessuser.github.io/pymdown-extensions/extensions/mark/) Insert `mark` tags.  Syntax uses `=`.
    - [pathconverter](http://facelessuser.github.io/pymdown-extensions/extensions/pathconverter/) Provides absolute or relative path conversions for relative links.
    - [plainhtml](http://facelessuser.github.io/pymdown-extensions/extensions/plainhtml/) Strip out id, style, class attributes and/or comments to get a stripped down HTML output.
    - [progressbar](http://facelessuser.github.io/pymdown-extensions/extensions/progressbar/) Adds syntax for adding progress bars.
    - [smartsymbols](http://facelessuser.github.io/pymdown-extensions/extensions/smartsymbols/) Adds a number of shorthand notation for selected symbols.
    - [superfences](http://facelessuser.github.io/pymdown-extensions/extensions/superfences/) Nested fences and flow charts and sequence diagrams (additional JS libraries required for charts and diagrams).
    - [tasklist](http://facelessuser.github.io/pymdown-extensions/extensions/tasklist/) Adds tasklist support.
    - [tilde](http://facelessuser.github.io/pymdown-extensions/extensions/tilde/) Insert `del` and `subscript` tags.  Syntax is built around `~`.
    - [inlinehilite](http://facelessuser.github.io/pymdown-extensions/extensions/inlinehilite/) Like CodeHilite, but for inline code blocks.

