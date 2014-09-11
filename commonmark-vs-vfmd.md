# CommonMark syntax vs. vfmd syntax

This page attempts to compare the syntaxes of [CommonMark] and [vfmd]
from the perspective of a Markdown document writer. The background for
this comparison is [this HackerNews conversation][HN] between John
MacFarlane, the primary author of the [CommonMark] spec, and myself,
the author of the [vfmd] spec.

Here are links to the syntaxes being compared:
[CommonMark][CommonMark syntax] and [vfmd][vfmd syntax].

[CommonMark]: http://commonmark.org
[CommonMark syntax]: http://jgm.github.io/stmd/spec.html
[vfmd]: http://www.vfmd.org/
[vfmd syntax]: http://www.vfmd.org/vfmd-spec/syntax/
[HN]: https://news.ycombinator.com/item?id=8267039

## Philosophy

While both CommonMark and vfmd attempt to provide an unambiguous
specification for Markdown, their goals and priorities appear to
be somewhat different:

 1. **Readability vs. ease-of-parsing**

    One of CommonMark's [stated goals][CommonMark] is to make the syntax
    "easier to parse".

    For vfmd, ease-of-parsing is [not a goal][vfmd_goals] at all and
    that does not come in the way of designing the syntax. Readability,
    and behaving intuitively and consistently are prioritized over
    ease-of-parsing.

 2. **Extras**

    As of writing this, there doesn't seem to be a documented policy on
    what syntax constructs CommonMark wants to eventually cover in their
    spec, what it wants to support as extensions, and how the extensions
    should be integrated.

    CommonMark already includes fenced code blocks, and might possibly
    include [other][extra_talk_1] [constructs][extra_talk_2] in the
    future. There's also some discussion on
    [CommonMark extensions][extra_talk_ext].

    vfmd specifies only the syntax constructs that were defined in John
    Gruber's original Markdown, and includes information on how
    additional syntax constructs can be added, while remaining in control
    of how the additional constructs impact handling of the the core
    constructs.

    vfmd [aims to provide a core-syntax-only-spec][vfmd_goals] that
    enable different flavours to behave consistently for
    the core syntax constructs, while allowing them to diverge in
    their own specialized syntax constructs.

[extra_talk_1]: http://talk.commonmark.org/t/81/12
[extra_talk_2]: http://talk.commonmark.org/t/115/8
[extra_talk_ext]: http://talk.commonmark.org/category/extensions
[vfmd_goals]: http://www.vfmd.org/introduction/#goals

## Similarities

There are some aspects in which both CommonMark and vfmd have picked
similar ways to diverge from the original Markdown syntax:

 1. Lists:
     -  Both CommonMark and vfmd use a vertical-alignment-based list
        content indentation instead of the [4-space rule]
     -  In ordered lists, the first number is used as the starting
        number of the list
     -  In unordered lists, changing the list bullet character starts
        a new list
     -  Two blank lines can be used to end a list (and all sublists)
 2. HTML blocks:
     -  In both CommonMark and vfmd, a HTML `div` (or similar) block ends at
        the next blank line, rather than at the next closing `div` tag

[4-space rule]: http://www.vfmd.org/differences/#lists-and-4-space-rule

## Major syntax differences

These differences are "major" in the sense that these can potentially
require significant changes in one spec to make it behave like the other
spec.

### Block elements

 1. **"Loose" and "tight" in lists:**

    In CommonMark, "loose" and "tight" [apply to the whole
    list][cm_lists], while in vfmd, they [apply to individual list
    items][vfmd_lists].

 2. **Start of HTML blocks:**

    CommonMark requires that HTML-block-starting tags (like `div`
    tags) be placed at the [start of a line][cm_html_block]; vfmd handles HTML block
    tags [anywhere in a line][vfmd_html_block], and includes any previous text as part
    of the block.

 3. **HTML blocks that can have blank lines:**

    vfmd allows `pre` / `script` / `style` elements [to contain blank
    lines][vfmd_html_block], but only if well-formed (i.e. iff matching
    opening-closing tags are found). CommonMark does not treat these
    elements specially, and [recommends][cm_html_blocks] using `&#10;`
    in place of a blank line within `pre` elements.

    This is related to <http://talk.commonmark.org/t/139/>.

[cm_lists]: http://jgm.github.io/stmd/spec.html#lists
[vfmd_lists]: http://www.vfmd.org/vfmd-spec/syntax/#lists

[cm_html_block]: http://jgm.github.io/stmd/spec.html#html-block
[cm_html_blocks]: http://jgm.github.io/stmd/spec.html#html-blocks
[vfmd_html_block]: http://www.vfmd.org/vfmd-spec/syntax/#verbatim-html

### Span elements

 1. **Emphasis:**

    - **Intra-word emphasis:**

      CommonMark allows using '*' for intra-word emphasis, but disallows
      using '_', while vfmd disallows any intra-word emphasis.

    - **Nested emphasis of the same kind:**

      In CommonMark, `*foo *bar**` is interpreted as em-within-em but
      `**foo* bar*` is not - CommonMark sees it as normal text.  vfmd
      treats both as em-within-em. The same difference can be seen
      for the strong-within-strong scenario.

      Also, CommonMark treats any sequence of four or more "*"s or "_"s
      as normal text. vfmd treats them as potential emphasis indicators
      irrespective of how long they are.

 2. **Span-level HTML:**

    When handling span-level HTML, CommonMark recognizes HTML tags but
    not HTML elements, so stuff like `*foo <u>bar* baz</u>*` (which
    outputs `<em>foo <u>bar</em> baz</u>*`) and `*<p>foo</p>*` (which
    outputs `<em><p>foo</p></em>`) result in invalid HTML output.

    vfmd recognizes span-level HTML elements and is aware of HTML
    nesting rules, so `*foo <u>bar* baz</u>*` outputs
    `<em>foo <u>bar* baz</u></em>` and `*<p>foo</p>*` is output as is.
    vfmd chooses to ignore some Markdown styling instead of outputting
    invalid HTML.
