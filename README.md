# The Software Verification Landscape

An interactive map of software verification and validation methods, the tools that implement them, their maturity, stack and where they fit in the software development lifecycle.

Its premise: now that AI agents write code faster than people can read it, what you can verify is the limit of what you can automate, and trust comes from a portfolio of methods at every stage.

## Viewing it

Live page: <https://krokoko.github.io/verification-landscape/>

Or open `index.html` in a browser. It is one self-contained file with no build step and no dependencies.

## Contents

- `index.html`: the write-up includes a [worked example of specification assurance](https://krokoko.github.io/verification-landscape/#specification-assurance) before implementation. The interactive catalogue maps verification layers and tools onto the SDLC and includes a rigour and scalability chart, testing types, requirements notations and interchange formats.
- `catalog/links.json`: every source used in the research with its fetch status, and every tool homepage linked from the page.
- `og.png`: the picture shown when a link to the page is shared.

The page is built from the public sources listed in the catalogue. Maturity ratings are the author's judgment calls, dated on the page, not vendor statements. Check a tool's own site before relying on one.

## Feedback

Found an error, a dead link or a missing tool? Please [open an issue](https://github.com/krokoko/verification-landscape/issues).

## Licence

MIT, see [LICENSE](LICENSE). The licence covers the page's code, layout and original text. Short quotations and article titles remain the work of the authors credited next to them, tool descriptions summarise each project's own documentation, and product names and trademarks belong to their owners. Listing a tool is not an endorsement by or of its maker.
