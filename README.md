# KubaOpoczka

Software engineer building browser-native systems you can inspect, question, and break.

[Live portfolio](https://smellybricc.github.io/verify/cv/) ·
[LinkedIn](https://www.linkedin.com/in/kubaopoczka/) ·
[Launch post](https://www.linkedin.com/feed/update/urn:li:ugcPost:7487977546567999488/)

## Systems you can break

<a href="https://smellybricc.github.io/faultline/">
  <img src="https://raw.githubusercontent.com/SmellyBricc/faultline/main/output/playwright/faultline-desktop.png" alt="Faultline distributed-systems failure laboratory" width="100%">
</a>

### [Faultline](https://smellybricc.github.io/faultline/)

Break a deterministic five-node distributed system and watch routing, quorum, latency, dropped writes, and recovery reconcile the same state.

`TypeScript` `React` `SVG` `deterministic simulation`

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://smellybricc.github.io/signal-garden/">
        <img src="https://raw.githubusercontent.com/SmellyBricc/signal-garden/main/output/playwright/signal-garden-desktop.png" alt="Signal Garden audio-reactive generative instrument">
      </a>
      <h3><a href="https://smellybricc.github.io/signal-garden/">Signal Garden</a></h3>
      <p>Turn microphone or local audio into a reproducible generative organism. The signal never leaves the browser.</p>
      <p><code>Web Audio</code> <code>Canvas</code> <code>local-only</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://smellybricc.github.io/second-order/">
        <img src="https://raw.githubusercontent.com/SmellyBricc/second-order/main/output/playwright/second-order-desktop.png" alt="Second Order counterfactual decision laboratory">
      </a>
      <h3><a href="https://smellybricc.github.io/second-order/">Second Order</a></h3>
      <p>Change one assumption and trace 10,000 seeded futures through a visible causal model.</p>
      <p><code>Monte Carlo</code> <code>Web Worker</code> <code>shareable state</code></p>
    </td>
  </tr>
</table>

## Proof, not promises

The July 2026 launch check for these three systems produced:

- 3 successful production builds
- 16 passing automated tests
- 0 known npm vulnerabilities
- no accounts, analytics, telemetry, remote scripts, or public source maps

Each repository includes its architecture, security model, tests, live deployment, and honest limitations.

## Other work

- [Verify](https://smellybricc.github.io/verify/) — verify a genuine 2048-bit RSA/DKIM signature in the browser without a crypto library.
- [Zustand DevTools](https://github.com/SmellyBricc/zustand-devtools) — inspect live React state, timelines, and safe time travel from Chrome DevTools.
- [Evidence Studio](https://smellybricc.github.io/evidence-studio-site/) — local-first accessibility evidence workflow with a downloadable standalone report.
- [Auditable CV](https://smellybricc.github.io/verify/cv/) — a CV whose public claims check themselves against live GitHub and npm data.

## How I work

1. Write down the behaviour and constraints.
2. Separate the domain model from the interface.
3. Build the interaction that makes the hard part visible.
4. Test deterministically, audit dependencies, and inspect the production build.
5. State what the system cannot prove.

I use AI coding agents as implementation tooling. Product judgment, architecture, testing, security review, and final verification are mine.

© 2026 Kuba Opoczka.
