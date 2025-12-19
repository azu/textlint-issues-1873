# Test for textlint issue #1873

This should not be modified (wrapped with textlint-disable without blank lines):

<!-- textlint-disable -->
> 'MarkdownInstance' is a type and must be imported using a type-only import when 'verbatimModuleSyntax' is enabled.
<!-- textlint-enable -->

This should be modified (not wrapped):

> 'MarkdownInstance' is a type and must be imported using a type-only import when 'verbatimModuleSyntax' is enabled.
