# LIA-Code

**Une algèbre de raisonnement non commutative, lisible par un humain et compilable par une IA.**

*English version below.*

<p>
<a href="spec/v1.0.2/Annexe-E-Schemas/fig-plan.svg"><img height="160" src="spec/v1.0.2/Annexe-E-Schemas/fig-plan.svg" alt="Plan d'un Livre : manifeste, déclarations, Constructs, pipeline, paragraphes" title="Le plan d'un Livre : cliquer pour agrandir"></a>&nbsp;&nbsp;
<a href="spec/v1.0.2/Annexe-E-Schemas/fig-livre.svg"><img height="160" src="spec/v1.0.2/Annexe-E-Schemas/fig-livre.svg" alt="Le Livre et le manifeste, en schémas de syntaxe" title="Le Livre et le manifeste : cliquer pour agrandir"></a>&nbsp;&nbsp;
<a href="spec/v1.0.2/Annexe-E-Schemas/fig-guess.svg"><img height="160" src="spec/v1.0.2/Annexe-E-Schemas/fig-guess.svg" alt="Vie d'un appel de {Guess}" title="Vie d'un appel de {Guess} : cliquer pour agrandir"></a>&nbsp;&nbsp;
<a href="spec/v1.0.2/Annexe-E-Schemas/fig-within.svg"><img height="160" src="spec/v1.0.2/Annexe-E-Schemas/fig-within.svg" alt="Vie d'un appel de {Within}" title="Vie d'un appel de {Within} : cliquer pour agrandir"></a>&nbsp;&nbsp;
<a href="spec/v1.0.2/Annexe-E-Schemas/fig-dunn.svg"><img height="160" src="spec/v1.0.2/Annexe-E-Schemas/fig-dunn.svg" alt="Vie d'un appel de {Dunn}" title="Vie d'un appel de {Dunn} : cliquer pour agrandir"></a>
</p>

*Le plan d'un Livre, sa syntaxe, puis un appel de `{Guess}`, de `{Within}` et de `{Dunn}` : cliquez pour agrandir.*

Français : [![DOI français](https://zenodo.org/badge/DOI/10.5281/zenodo.25608804.svg)](https://doi.org/10.5281/zenodo.25608804)
English: [![DOI English](https://zenodo.org/badge/DOI/10.5281/zenodo.25632865.svg)](https://doi.org/10.5281/zenodo.25632865)

LIA-Code sert à composer des raisonnements, connus (bibliothèque) ou actuels, autour d'hypothèses exprimées en langage courant. Un raisonnement s'écrit dans un Livre : ses étapes, ses points de contrôle et ce qu'il fait de chaque issue y sont visibles. Le langage est ré-entrant et fractal.

Il est construit sur la logique intuitionniste. Un énoncé n'est tenu que s'il est construit. Ce qui n'est pas construit reste non établi, jamais faux. Une réfutation est elle aussi une construction.

## Un exemple

`{Dunn}` pèse un argument pour et un argument contre. Le Livre doit prévoir les quatre issues : non établi, réfuté, incertain (les deux tiennent ensemble), tenu.

```
Code(Ex_Dunn_Texte) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W0 : Routeur
    A : Attention

[Constructs]
[Dunn.Achat]
[Achat.NonEtabli]
    A
[Achat.Refute]
    A
[Achat.Incertain]
    A
[Achat.Tenu]
    A

[Pipeline]
    W0 >> {Achat}( "argument pour", "argument contre" )
```

Cet exemple vient de la spécification, §10bis.13.

## Lire la spécification

| Document | Pour qui |
|---|---|
| [Spécification v1.0.2, français](spec/v1.0.2/LIA-Code-Specification-v1_0_2.md) ([PDF](spec/v1.0.2/LIA-Code-Specification-v1_0_2.pdf)) | Le texte de référence, le seul qui fait foi |
| [Spécification v1.0.2, anglais](spec/v1.0.2/LIA-Code-Specification-v1_0_2-EN.md) ([PDF](spec/v1.0.2/LIA-Code-Specification-v1_0_2-EN.pdf)) | Traduction |
| [Version condensée, français](spec/v1.0.2/LIA-Code-Specification-v1_0_2-CONDENSEE.md) | À donner à une IA qui lit ou écrit du LIA-Code |
| [Version condensée, anglais](spec/v1.0.2/LIA-Code-Specification-v1_0_2-CONDENSED-EN.md) | Traduction de la condensée, pour le même usage |

Pour commencer : le §1 (objet et portée), le §3 (lexique), puis les schémas de l'Annexe E. La grammaire EBNF est au §4.

## État

La v1.0.2 est publiée sur Zenodo depuis le 24 décembre 2026, et sa traduction anglaise depuis le 25 décembre. Ce dépôt contient la spécification, pas d'exécuteur ni de compilateur. La spécification n'a pas été relue par des pairs et aucun gain n'a été mesuré à ce jour.

Le projet ne cherche pas encore de contributeurs : les *pull requests* ne sont pas examinées pour l'instant.

Une ambiguïté, une erreur, un exemple qui ne se lit pas ? Ouvrez une *issue* en citant le paragraphe.

## Licence et citation

© 2025-2026 Luc Chevry. Spécification publiée sous licence [CC BY-NC 4.0](LICENSE) : recherche et enseignement non lucratifs libres, avec citation de l'auteur. Usage commercial : sur accord de Luc Chevry.

LIA-Code est une marque de LIA, Information Services.

Antériorité : dépôt e-Soleau INPI DSO2026052945 du 24 décembre 2026.

Pour citer le texte de référence : Chevry, L. (2026). *LIA-Code v1.0.2 Release : Algèbre de Raisonnement Non-Commutative pour Orchestration LLM, HRM, SLM et Agents Autonomes*. Zenodo. https://doi.org/10.5281/zenodo.25608804

---

## English

**A non-commutative algebra of reasoning that a human can read and an AI can compile.**

<p>
<a href="spec/v1.0.2/Annex-E-Diagrams/fig-plan.svg"><img height="160" src="spec/v1.0.2/Annex-E-Diagrams/fig-plan.svg" alt="Plan of a Book: manifest, declarations, Constructs, pipeline, paragraphs" title="The plan of a Book: click to enlarge"></a>&nbsp;&nbsp;
<a href="spec/v1.0.2/Annex-E-Diagrams/fig-livre.svg"><img height="160" src="spec/v1.0.2/Annex-E-Diagrams/fig-livre.svg" alt="The Book and the manifest, as syntax diagrams" title="The Book and the manifest: click to enlarge"></a>&nbsp;&nbsp;
<a href="spec/v1.0.2/Annex-E-Diagrams/fig-guess.svg"><img height="160" src="spec/v1.0.2/Annex-E-Diagrams/fig-guess.svg" alt="Life of a call of {Guess}" title="Life of a call of {Guess}: click to enlarge"></a>&nbsp;&nbsp;
<a href="spec/v1.0.2/Annex-E-Diagrams/fig-within.svg"><img height="160" src="spec/v1.0.2/Annex-E-Diagrams/fig-within.svg" alt="Life of a call of {Within}" title="Life of a call of {Within}: click to enlarge"></a>&nbsp;&nbsp;
<a href="spec/v1.0.2/Annex-E-Diagrams/fig-dunn.svg"><img height="160" src="spec/v1.0.2/Annex-E-Diagrams/fig-dunn.svg" alt="Life of a call of {Dunn}" title="Life of a call of {Dunn}: click to enlarge"></a>
</p>

*The plan of a Book, its syntax, then a call of `{Guess}`, `{Within}` and `{Dunn}`: click to enlarge.*

LIA-Code composes reasoning, known (from a library) or current, around hypotheses stated in plain language. A piece of reasoning is written as a Book: its steps, its checks and what it does with each outcome are all visible. The language is re-entrant and fractal.

It is built on intuitionistic logic. A statement is held only if it is constructed. What is not constructed is not established, never false. A refutation is itself a construction.

In the example above, `{Dunn}` weighs an argument for and an argument against. The Book must provide for all four outcomes: not established (`NonEtabli`), refuted (`Refute`), uncertain because both sides hold (`Incertain`), and held (`Tenu`). Keywords stay in French in every Book.

Read the [English translation](spec/v1.0.2/LIA-Code-Specification-v1_0_2-EN.md) ([PDF](spec/v1.0.2/LIA-Code-Specification-v1_0_2-EN.pdf)), or give the [condensed English version](spec/v1.0.2/LIA-Code-Specification-v1_0_2-CONDENSED-EN.md) to an AI that reads or writes LIA-Code. The French text is authoritative. This repository holds the specification only, with no runtime or compiler. It has not been peer reviewed, and no gain has been measured so far.

The project is not looking for contributors yet: pull requests are not being reviewed for now.

An ambiguity, a mistake, an example that does not read well? Open an issue and quote the section.

© 2025-2026 Luc Chevry. Published under [CC BY-NC 4.0](LICENSE): free for non-commercial research and teaching, with attribution. Commercial use by agreement with Luc Chevry. LIA-Code is a trademark of LIA, Information Services.

To cite the English translation: Chevry, L. (2026). *LIA-Code v1.0.2 Release: Non Commutative Reasoning Algebra for LLM, HRM, SLM and Agentic Orchestration*. Zenodo. https://doi.org/10.5281/zenodo.25632865
