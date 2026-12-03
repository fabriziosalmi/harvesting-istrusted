# Harvesting `isTrusted`

Empirical evidence that behavioral bot mitigation is bypassable at the browser
trust boundary.

This repository contains a security-research preprint and its LaTeX source. It
does **not** contain any exploit, bypass implementation, dataset, or tooling
(see [What this repository does not contain](#what-this-repository-does-not-contain)).

- Paper (PDF): [`paper/harvesting-istrusted.pdf`](paper/harvesting-istrusted.pdf)
- Source: [`paper/main.tex`](paper/main.tex), [`paper/references.bib`](paper/references.bib)

The affected product and vendor are intentionally not named. See
[DISCLOSURE.md](DISCLOSURE.md) for the full coordinated-disclosure record.

## Summary

Behavioral bot-mitigation systems (the dominant commercial behavioral CAPTCHA
products and challenge-based edge gates) rely on the DOM `isTrusted` flag to
tell genuine hardware input from synthetic automation. The flag is set by the
browser engine and cannot be forged from page JavaScript, which makes it the
de-facto trust anchor of the whole behavioral-detection paradigm.

The paper shows that the Chrome DevTools Protocol (CDP) routinely produces
`isTrusted=true` events at the browser-process layer, below the JavaScript
sandbox, and that this property is the load-bearing signal in passing a leading
commercial behavioral challenge: no `isTrusted=false` session passed, though at
n=10 that gap is not yet statistically significant on its own (Study A), and it
is not sufficient in isolation, because the fingerprint layer must also be
satisfied (Study B). The result is a structural property of the trust boundary,
not a coding bug in any one product.

### Two ablation studies

- **Study A (`isTrusted`).** JavaScript-dispatched clicks with a full
  Bezier + Fitts trajectory (`isTrusted=false`) score 0/10. CDP injection with no
  trajectory at all (`isTrusted=true`) scores 4/10. The biomechanical layer adds
  no measurable benefit: the trust flag is what matters.
- **Study B (PluginArray).** An 11-arm ablation over `navigator.plugins` isolates
  a previously undocumented fingerprint-detection vector: the vendor invokes
  `PluginArray` methods through the WebIDL internal-slot binding, not the
  prototype chain. A one-line corrective patch that re-binds proxied methods to
  the genuine target lifts the pass rate from 0/20 to 20/20
  (Fisher exact, p < 10^-10).

Together the two studies cover both the trust flag and the fingerprint surface
the trust flag cannot rescue.

## Why it cannot be patched at the application layer

Any detection written in JavaScript is limited to signals JavaScript can
observe, and `isTrusted=true` from a CDP event is indistinguishable from
`isTrusted=true` from a hardware event at that layer. Fingerprint vectors such
as the PluginArray check are moving targets for the same reason: patches track
detectors as long as the detection budget stays inside the sandbox.

### Proposed direction: move the trust anchor below the browser

The paper argues the only durable mitigation attests the physical origin of
input events below the browser, and discusses:

- **Hardware-backed input attestation** (TPM-signed input tokens).
- **OS-level SecureInput**, extending the macOS keyboard mechanism to pointer input.
- **WebAuthn user-presence assertions** binding challenge completion to a hardware
  authenticator's user-presence check. This is the only candidate deployable today
  on commodity hardware.

It also sets out a realistic defense-in-depth posture: a deterministic
network-layer rule set, the existing behavioral layer (useful on the long tail of
unsophisticated attackers), and a consensually trained server-side behavioral
model admitted only after an independent layer has established a positive identity.

## What this repository does not contain

This is a research publication, not a tool. The browser harness, the exploitation
code, the ablation runner, the datasets, and the coordinates of the target
deployment are **not** released here and will **not** be shared with any third
party under any circumstances, regardless of academic, institutional, or
commercial credentials. There is no NDA, research-purpose agreement, or other
instrument that changes this. The restriction exists specifically to prevent
operational weaponization. The author accepts no responsibility for any
independent re-implementation by third parties.

The statistical results in the paper can be reproduced from the aggregated counts
in the paper's own tables, with no access to any implementation or dataset.

## Citation

```bibtex
@misc{salmi2026istrusted,
  author = {Fabrizio Salmi},
  title  = {Harvesting isTrusted: Empirical Evidence that Behavioral Bot
            Mitigation is Bypassable at the Browser Trust Boundary},
  year   = {2026},
  doi    = {10.13140/RG.2.2.12519.89768},
  url    = {https://doi.org/10.13140/RG.2.2.12519.89768},
  note   = {Security research preprint}
}
```

## License

The paper and its source are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). No software is included
in this repository. See [LICENSE](LICENSE).

## Author

Fabrizio Salmi, independent security researcher, Genova, Italy.
