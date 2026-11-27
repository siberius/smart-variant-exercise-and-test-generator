# Smart Prompt: Parallel Variant Exercise and Test Generator

> Article and context on Vibemaker: [Parallel Variant Exercise and Test Generator](https://vibemaker.cz/clanek/generator-variant-testu-a-b-c/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/generator-variant-testu-a-b-c/">
    <img src="docs/nahled.gif" alt="Parallel Variant Exercise and Test Generator">
  </a>
</p>

[Česky](README.cs.md)

A didactic prompt for teachers and assessment authors that generates parallel test variants with identical point distribution and cognitive demand, a full teacher answer key and a GDPR-safe pseudocode anonymization sheet.

## Run

1. Open [en/smart-variant-exercise-and-test-generator.md](en/smart-variant-exercise-and-test-generator.md) (or the Czech edition [cs/smart-generator-cviceni-variant-a-b-c.md](cs/smart-generator-cviceni-variant-a-b-c.md)).
2. Copy the entire Markdown content and paste it as a system prompt or first message in your AI assistant (ChatGPT, Claude, Gemini or a compatible workflow).
3. Answer the Phase 1 entry diagnostic questions supplied by the assistant. Phase 1 blocks generation until topic, target group, variant count, student count, time/points and output format (.docx or chat) are supplied.

## Features

- Four-part default structure totaling 36 points: contextual gap-fill (15 pts, Bloom L1–L2), open-ended explanation (9 pts, L2–L3), practical problem-solving (6 pts, L3–L4) and term matching (6 pts, L1–L3).
- Color-coded variant headers (Blue `#1F4E79`, Red `#7B1F26`, Green `#1E5631`, Purple `#4A235A`).
- Complete teacher answer key with grading scale, synonym/typo rules and Bloom's taxonomy table.
- Separate-page anonymization sheet generating unique legibility-filtered pseudocodes (omitting `0/O` and `1/I/l`) so scanned tests contain no student names when uploaded for AI grading (Phase 5).
- Supports chat output or downloadable `.docx` specifications with UTF-8 diacritics protection.
- After grading scans, explicitly offers a detailed exercise-by-exercise evaluation both for the whole class (by task and Bloom level) and individually per student pseudocode (in chat or `.docx`).

## What it is not

This repository is a prompt specification, not a standalone `.docx` compiler or LMS grading platform. Exporting `.docx` files requires a host AI environment with code execution or file generation enabled.

## Languages

Both `en/smart-variant-exercise-and-test-generator.md` and `cs/smart-generator-cviceni-variant-a-b-c.md` implement the same 5-phase workflow; the Czech version uses Czech grading terminology (`známka 1–5`).

## Data and privacy

Designed specifically to keep student names off test papers via pseudocodes. The teacher keeps the lookup sheet offline and never uploads student names to AI.

## Files

| File | Purpose |
|---|---|
| [en/smart-variant-exercise-and-test-generator.md](en/smart-variant-exercise-and-test-generator.md) | English prompt edition |
| [cs/smart-generator-cviceni-variant-a-b-c.md](cs/smart-generator-cviceni-variant-a-b-c.md) | Czech prompt edition |
| [README.md](README.md) | English documentation |
| [README.cs.md](README.cs.md) | Czech documentation |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [LICENSE](LICENSE) | CC0 1.0 Universal dedication |

## License and author

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Author credit is informational.

### Author

**Luděk Sušický** — biologist, secondary-school and university teacher of computing subjects

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — more educational projects and open-source applications

[GitHub repository](https://github.com/siberius/smart-variant-exercise-and-test-generator)
