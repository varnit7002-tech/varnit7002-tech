# Varnit Yadav

First-year B.Tech CS student in Bengaluru. Most of my time goes into open source: I pick a project, run it, find what's actually broken, reproduce it, and send the fix.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Merged upstream

| Project | PR | What changed |
| --- | --- | --- |
| OWASP · MASTG | [#4063](https://github.com/OWASP/mastg/pull/4063) | Replaced the outdated Cydia and SSL Kill Switch 2 steps in the iOS techniques |
| OWASP · MASTG | [#4064](https://github.com/OWASP/mastg/pull/4064) | Duplicate ID check in CI now also covers `knowledge/` and `tests/` |

## Security credits

| Project | Advisory | Issue |
| --- | --- | --- |
| Zulip | [GHSA-v36w-q3m9-2xm2](https://github.com/zulip/zulip/security/advisories/GHSA-v36w-q3m9-2xm2) | Guests could download a channel's files without being subscribed |
| Zulip | [GHSA-fm99-v63h-q6wv](https://github.com/zulip/zulip/security/advisories/GHSA-fm99-v63h-q6wv) | Files stayed downloadable after the messages linking them were gone |

## In review

| Project | PR | What it fixes |
| --- | --- | --- |
| Antrea (CNCF) | [#8766](https://github.com/antrea-io/antrea/pull/8766) | `antctl get appliedtogroup` panic on non-Pod members |
| Antrea (CNCF) | [#8791](https://github.com/antrea-io/antrea/pull/8791) | Duplicate AppliedToGroup members for NodePort Services |
| OWASP · MASTG | [#4019](https://github.com/OWASP/mastg/pull/4019) | Wrong line numbers in DEMO-0007 and DEMO-0093 |
| OWASP · MASTG | [#4071](https://github.com/OWASP/mastg/pull/4071) | bmgr backup script kept going after "Backup failed" |
| Zulip | [#40962](https://github.com/zulip/zulip/pull/40962) | Unsaved message edits lost when a topic is moved |
| SymPy | [#30723](https://github.com/sympy/sympy/pull/30723), [#31028](https://github.com/sympy/sympy/pull/31028), [#31698](https://github.com/sympy/sympy/pull/31698) | `is_rational` for inverse trig, `manualintegrate` substitution, `tolist` on zero-size arrays |

<details>
<summary>Bugs I've reported</summary>

- **OWASP MASTG**: [#4011](https://github.com/OWASP/mastg/issues/4011), [#4014](https://github.com/OWASP/mastg/issues/4014), [#4015](https://github.com/OWASP/mastg/issues/4015), [#4018](https://github.com/OWASP/mastg/issues/4018), [#4055](https://github.com/OWASP/mastg/issues/4055), [#4061](https://github.com/OWASP/mastg/issues/4061), [#4062](https://github.com/OWASP/mastg/issues/4062)
- **Antrea**: [#8757](https://github.com/antrea-io/antrea/issues/8757) IPv6 range size overflow, [#8765](https://github.com/antrea-io/antrea/issues/8765) antctl panic
- **PipeCD**: [#7866](https://github.com/pipe-cd/pipecd/issues/7866) onRollback runs even with autoRollback off
- **gittuf**: [gittuf#1894](https://github.com/gittuf/gittuf/issues/1894), [visualizer#234](https://github.com/gittuf/visualizer/issues/234)
- **Gemara**: [go-gemara#189](https://github.com/gemaraproj/go-gemara/issues/189)
- **Sigstore**: [helm-charts#1325](https://github.com/sigstore/helm-charts/issues/1325)
- **Zulip**: [#40478](https://github.com/zulip/zulip/issues/40478), [#40485](https://github.com/zulip/zulip/issues/40485)

</details>

## What I'm building

**[Nirman](https://nirman-teal.vercel.app)**: a house planning helper for Bengaluru plots. You give it the plot and what your family needs. It checks setback, ground coverage and FAR rules, and draws a 2D layout where rooms snap to a grid and never overlap. Python (Flask), JavaScript, SVG, pytest.

**[Typing Guruji](https://github.com/varnit7002-tech/typing-guruji)**: a typing coach that tracks which keys you get wrong and builds practice around them. JavaScript, Firebase.

**[gemara-lab](https://github.com/varnit7002-tech/germa)**: scripts that check whether the Gemara spec, its Go SDK and its docs agree with each other. Found a round-trip bug in go-gemara along the way.
