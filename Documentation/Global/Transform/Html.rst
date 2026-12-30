:navigation-title: transform.html

..  include:: /Includes.rst.txt
..  _typo3-fluid-transform-html:

==============================================
Transform.html ViewHelper `<f:transform.html>`
==============================================

..  typo3:viewhelper:: transform.html
    :source: ../../Global.json
    :display: tags,description,gitHubLink
    :noindex:

..  contents:: Table of contents

..  _typo3-fluid-transform-html-example:

Examples
========

..  _typo3-fluid-transform-html-default-parameters:

Default parameters
------------------

..  code-block:: html
    :caption: packages/my_extension/Resources/Private/Templates/Content/Text.fluid.html

    <f:transform.html selector="a.href" onFailure="removeEnclosure">
      <a href="t3://page?uid=1" class="home">Home</a>
    </f:transform.html>

..  code-block:: html
    :caption: Output

    <a href="https://example.com/home" class="home">Home</a>

..  _typo3-fluid-transform-html-inline-notation:

Inline notation
---------------

..  code-block:: html
    :caption: packages/my_extension/Resources/Private/Templates/Content/Text.fluid.html

    {content -> f:transform.html(selector:'a.href', onFailure:'removeEnclosure')}

..  _typo3-fluid-transform-html-markup:

How the ViewHelper changes invalid HTML
=======================================

..  versionchanged:: 15.0
    :changelog: important-111440-1794584649

    The ViewHelper uses the HTML5 parser of PHP. For invalid markup, the
    output can differ from the output in TYPO3 v14.

The ViewHelper parses its whole content as HTML5 and writes it again, not only
the links. It corrects invalid markup in the same way as a browser:

*   An element such as `<div>` cannot close itself. TYPO3 ignores the slash in
    `<div />`, so the element also encloses the content after it.
*   Table rows and cells outside of a table lose their tags. Only their
    content stays.

..  code-block:: html
    :caption: packages/my_extension/Resources/Private/Templates/Content/Text.fluid.html

    <f:transform.html>
      <div class="icon" />Text
      <td>Cell</td>
    </f:transform.html>

..  code-block:: html
    :caption: Output

    <div class="icon">Text
    Cell
    </div>

Valid markup keeps its meaning, but the notation can change. For example,
`<img src="logo.png" alt>` becomes `<img src="logo.png" alt="">`, and `<br />`
becomes `<br>`.

The names in the argument `selector` are not case-sensitive: `A.HREF` finds the
same links as `a.href`.

..  _typo3-fluid-transform-html-arguments:

Arguments of the `<f:transform.html>` ViewHelper
================================================

..  typo3:viewhelper:: transform.html
    :source: ../../Global.json
    :display: arguments-only
