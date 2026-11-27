# Smart Prompt: Generátor paralelních variant cvičení a testů (A, B, C...)

> Online článek a kontext na Vibemaker: [Generátor variantních cvičení a testů](https://vibemaker.cz/clanek/generator-variant-testu-a-b-c/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/generator-variant-testu-a-b-c/">
    <img src="docs/nahled.gif" alt="Generátor variantních cvičení a testů">
  </a>
</p>

[English](README.md)

Didaktický prompt pro učitele a tvůrce testů, který ze zadaného učiva vytvoří paralelní varianty zadání se stejnou bodovou dotací a kognitivní náročností, kompletní učitelský klíč a anonymizační arch s pseudokódy pro bezpečné vyhodnocení.

## Spuštění

1. Otevřete soubor [cs/smart-generator-cviceni-variant-a-b-c.md](cs/smart-generator-cviceni-variant-a-b-c.md) (nebo anglickou verzi [en/smart-variant-exercise-and-test-generator.md](en/smart-variant-exercise-and-test-generator.md)).
2. Zkopírujte celý obsah souboru a vložte jej jako systémový prompt nebo první zprávu do svého AI asistenta (ChatGPT, Claude, Gemini či jiného kompatibilního nástroje).
3. Odpovězte na vstupní diagnostické otázky z Fáze 1. Fáze 1 zablokuje generování, dokud nezadáte téma, cílovou skupinu, počet variant, počet žáků, časovou a bodovou dotaci a formát výstupu (.docx nebo chat).

## Funkce

- Výchozí čtyřdílná struktura za 36 bodů: kontextová doplňovačka (15 b., Bloom L1–L2), otevřené vysvětlení (9 b., L2–L3), aplikační úlohy (6 b., L3–L4) a přiřazování pojmů (6 b., L1–L3).
- Barevné kódování hlaviček variant (modrá `#1F4E79`, červená `#7B1F26`, zelená `#1E5631`, fialová `#4A235A`).
- Kompletní učitelský klíč se stupnicí hodnocení, pravidly pro synonyma či překlepy a tabulkou Bloomovy taxonomie.
- Samostatný anonymizační arch na oddělené stránce s unikátními pseudokódy bez zaměnitelných znaků (`0/O`, `1/I/l`), aby naskenované testy neobsahovaly jména žáků při AI vyhodnocení (Fáze 5).
- Podpora výstupu přímo v chatu i generování `.docx` souborů s ochranou UTF-8 diakritiky.
- Po vyhodnocení skenů výslovně nabízí podrobné hodnocení každého jednotlivého cvičení, a to souhrnně pro třídu (podle úloh a Bloomovy taxonomie) i individuálně ke každému žákovskému pseudokódu (v chatu nebo jako `.docx`).

## Co projekt není

Tento repozitář je specifikace promptu, nikoli samostatný generátor `.docx` ani LMS systém. Vytvoření souborů `.docx` ke stažení vyžaduje AI prostředí s podporou spouštění kódu nebo generování souborů.

## Jazyky

Anglická verze `en/smart-variant-exercise-and-test-generator.md` i česká verze `cs/smart-generator-cviceni-variant-a-b-c.md` sdílejí stejný 5fázový postup; česká verze používá českou klasifikační stupnici (1–5).

## Data a soukromí

Navrženo tak, aby na testech nebyly osobní údaje žáků, ale pouze pseudokódy. Převodní tabulku se jmény si učitel uchovává výhradně offline a do AI ji nenahrává.

## Soubory

| Soubor | Účel |
|---|---|
| [cs/smart-generator-cviceni-variant-a-b-c.md](cs/smart-generator-cviceni-variant-a-b-c.md) | Česká varianta promptu |
| [en/smart-variant-exercise-and-test-generator.md](en/smart-variant-exercise-and-test-generator.md) | Anglická varianta promptu |
| [README.md](README.md) | Anglická dokumentace |
| [README.cs.md](README.cs.md) | Česká dokumentace |
| [CHANGELOG.md](CHANGELOG.md) | Historie verzí |
| [LICENSE](LICENSE) | Veřejné uvolnění CC0 1.0 Universal |

## Licence a autor

Texty promptů i dokumentace jsou uvolněny jako volné dílo pod licencí [CC0 1.0 Universal](LICENSE). Uvedení autora má informační charakter.

### Autor

**Luděk Sušický** — biolog, středoškolský a vysokoškolský učitel informatických předmětů

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — další vzdělávací projekty a otevřené aplikace

[Repozitář na GitHubu](https://github.com/siberius/smart-variant-exercise-and-test-generator)
