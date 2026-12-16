# VerifIA · Protecting the rules behind ML tests

**Amir Ghadimi** · AI Research Intern · Polytechnique Montréal · March to May 2026

[One-page PDF](./Amir_Ghadimi_VerifIA.pdf) · [Public framework](https://github.com/VerifIA/verifia) · [Documentation](https://docs.verifia.ca/)

## Can a model pass without improving?

[VerifIA](https://www.verifia.ca/) is a Python framework that checks machine learning models against rules for a specific domain. A language model can help write and revise those rules. My work on VerifIA 2.0 focused on what happens when a proposed revision quietly makes a failed test easier to pass.

**Illustrative example.** A delivery takes 33 minutes when the model predicted 25. The prediction misses by 8 minutes under either rule.

| Rule | Allowed error | Observed error | Result |
| --- | ---: | ---: | --- |
| Original rule | 5 min | 8 min | Fail |
| Proposed revision | 10 min | 8 min | Pass |

**Only the tolerance changed.** The model made the same prediction both times. This example uses synthetic data.

## My contributions

- **Safeguards.** I designed **16 checks** to prevent automated edits from silently weakening verification criteria.
- **Rule generation.** I integrated Tavily search so the language model could use domain knowledge and dataset constraints when drafting YAML specifications. I refined **27 prompts** with worked examples and added a review step to flag contradictions.
- **Benchmarking.** I ran the verification, diagnosis and repair workflow on **7 TabArena datasets** with scikit-learn and AutoGluon models.

## How I would check a proposed fix

I’d first hold the prediction constant and run it against both versions of the rule. If the result changes, the revised rule accounts for that difference. I’d then check whether the new tolerance is justified by the original requirements.

---

I worked on VerifIA 2.0 in the lab’s Azure DevOps repository. The GitHub link above points to the public framework.

[GitHub profile](https://github.com/Sraldon24) · [LinkedIn](https://www.linkedin.com/in/amir-ghadimi04/)
