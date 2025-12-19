# Textlint Issue #1873 Reproduction

Reproduction case for [textlint/textlint#1873](https://github.com/textlint/textlint/issues/1873).

## Issue Summary

The issue reported that blockquote content is modified when wrapped with `textlint-disable` comments. However, the actual problem is that **textlint-disable comments don't work without proper filter configuration**.

## How to Use textlint-disable Comments

To use `textlint-disable` and `textlint-enable` comments, you **must** add the filter configuration to your `.textlintrc.json`:

```json
{
  "filters": {
    "comments": true
  },
  "rules": {
    // your rules here
  }
}
```

### Installation

Install the required filter package:

```bash
npm install --save-dev textlint-filter-rule-comments
```

### Usage

Once the filter is configured, you can disable textlint rules using HTML comments:

```markdown
<!-- textlint-disable -->
> This content will be ignored by all textlint rules
<!-- textlint-enable -->
```

**Note**: Blank lines around the comments are optional and don't affect functionality.

## Reproduction

1. Install dependencies:
   ```bash
   npm install
   ```

2. Run textlint without filter configuration:
   ```bash
   # Remove filters from .textlintrc.json first
   ./node_modules/.bin/textlint test.md
   # Result: Errors detected even inside textlint-disable comments
   ```

3. Run textlint with filter configuration:
   ```bash
   # Add filters to .textlintrc.json
   ./node_modules/.bin/textlint test.md
   # Result: Content inside textlint-disable is properly ignored
   ```

## References

- [textlint-filter-rule-comments](https://github.com/textlint/textlint-filter-rule-comments)
- [Ignoring Text | textlint](https://textlint.org/docs/ignore/)
