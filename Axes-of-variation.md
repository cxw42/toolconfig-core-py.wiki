# Summary

"1" under "Num" means that this is the primary place settings are defined.

|Name||Num projects|Num devs|Num tools|Num organizations| |How often style changes|
|---|---|---|---|---|---|---|---|
|Project-centric (EC)||1|N|N|N/A|
|Personal||N|1|1..N|?|
|Tool-centric||N|N|1|?|
|Organizational||N|N|?|1|

# Specifics

## Project-centric (what EditorConfig is today)

> EditorConfig helps maintain consistent coding styles for multiple developers working on the same project across various editors and IDEs.
> -- <https://spec.editorconfig.org/#introduction-informative>

## "Personal"

> I have different project configurations ... as editorconfig is related to codestyle like eslint it would be great to reuse configs in every project.
> -- https://github.com/editorconfig/editorconfig/issues/236

## "Tool-centric"

The current approach for most tools --- each tool has its own configuration-file format.

## "Organizational"

> Should be helpful for huge companies across organizations and repositories.
> -- https://github.com/editorconfig/editorconfig/issues/236#issuecomment-1981783270

### Changes in style?

> We have many separate repositories in multiple separate VCS solutions and really don't want to have to copy/paste the same file to some 50+ repositories every time we make a change to it. 
> -- https://github.com/editorconfig/editorconfig/issues/236#issuecomment-2008253058

# Ways of combining/overriding

- Order within file (first wins or last wins)
- Level specified in files (e.g., [`global_level`](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files#precedence))
- `conf.d/` style --- numbers expressly define priorities of files
- priority+lexicographically ([libUCL, slide 12](https://papers.freebsd.org/2015/bsdcan/allanjude-UCL.files/allanjude-UCL-slides.pdf))