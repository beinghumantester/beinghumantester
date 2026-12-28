<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./dark-small.svg">
    <source media="(max-width: 600px)" srcset="./light-small.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./dark.svg">
    <img width="100%" src="./light.svg" alt="Being Human Tester: a timeline from manual testing to automation, AI testing and testing my own tools.">
  </picture>
</p>

<h1 align="center">Ujjwal Kumar Singh</h1>

<p align="center">
  <strong>Quality Engineer · SDET · AI Testing · Open Source</strong>
</p>

<p align="center">
  <a href="https://beinghumantester.com/">Website</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/BeingHumanTester/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://beinghumantester.com/publications">Writing</a> &nbsp;·&nbsp;
  <a href="https://beinghumantester.com/talks">Talks</a>
</p>

<p align="center">
  <img src="./assets/workbench.svg" width="100%" alt="Engineering workbench: four projects covering CI failure signals, AI evaluator validation, model conformance and MCP contract drift.">
</p>

I work across software testing, automation engineering and AI evaluation. Most of my public work takes the form of small tools and controlled experiments: start with a specific testing problem, make the behaviour observable, and document what the result does — and does not — establish.

## Project workbench

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · <a href="https://github.com/BeingHumanTester/flaky-finder">flaky-finder</a></h3>
      <sub>CI FAILURE ANALYSIS</sub>
      <p>Analyses CI failure logs and reports recognisable environment-related signals, with the matching log evidence.</p>
      <p><code>TypeScript</code> <code>CI logs</code> <code>Rules</code></p>
      <sub>Boundary: one log cannot establish that a test is genuinely intermittent.</sub>
    </td>
    <td width="50%" valign="top">
      <h3>02 · <a href="https://github.com/BeingHumanTester/librechat-evals">librechat-evals</a></h3>
      <sub>AI EVALUATOR VALIDATION</sub>
      <p>An evaluation harness for inference, agent behaviour and security, with deterministic checks and evaluator mutation testing.</p>
      <p><code>TypeScript</code> <code>Evaluation</code> <code>Mutation tests</code></p>
      <sub>Boundary: the current harness validation is mock-backed; real LibreChat behaviour is not yet validated.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · <a href="https://github.com/BeingHumanTester/camelid-evals">camelid-evals</a></h3>
      <sub>LOCAL MODEL CONFORMANCE</sub>
      <p>A multi-layer evaluation framework for Camelid, pinned to a documented CPU-only environment.</p>
      <p><code>Node.js</code> <code>API conformance</code> <code>LLM evaluation</code></p>
      <sub>Boundary: functional evaluations are separated from scaffold-only areas that need live capabilities.</sub>
    </td>
    <td width="50%" valign="top">
      <h3>04 · <a href="https://github.com/BeingHumanTester/mcp-tool-drift">mcp-tool-drift</a></h3>
      <sub>INTEGRATION & CONTRACT TESTING</sub>
      <p>A reproducible demo of a backend response changing in a way that leaves the API healthy but makes the agent return an incorrect answer.</p>
      <p><code>Python</code> <code>MCP</code> <code>Contract tests</code></p>
      <sub>Boundary: a successful HTTP response does not prove that the consumer understood the response correctly.</sub>
    </td>
  </tr>
</table>

## Notes from the experiments

These are the engineering details I want visitors to notice before they look at a technology list:

- **A failure signature is not a root cause.** `flaky-finder` keeps observed log text separate from conclusions about why a test failed.
- **An evaluator is also software under test.** `librechat-evals` uses seeded defects to check whether its evaluators can detect known problems; this does not replace validation against a real LibreChat instance.
- **A capability needs a matching environment.** `camelid-evals` records which checks run today and which need a live model, tool-capable instance or different backend.
- **Contracts matter at integration boundaries.** `mcp-tool-drift` demonstrates how a value changing from `completed` to `settled` can break an agent while the API still returns a successful response.

## Tools & technologies

<table>
  <tr>
    <td valign="top" width="50%">
      <strong>Regularly used</strong><br><br>
      Python · Selenium WebDriver · Pytest · BDD · Postman · Jenkins · Docker · Git
    </td>
    <td valign="top" width="50%">
      <strong>Current focus</strong><br><br>
      JavaScript · TypeScript · Playwright · AI evaluation · MCP · Local inference
    </td>
  </tr>
</table>

## Writing & talks

I share practical testing work, experiments and lessons from building tools.

<table>
  <tr>
    <td width="33%" valign="top">
      <strong><a href="https://beinghumantester.com/publications">Publications</a></strong><br>
      <sub>Long-form articles and technical writing.</sub>
    </td>
    <td width="33%" valign="top">
      <strong><a href="https://beinghumantester.com/talks">Talks</a></strong><br>
      <sub>Meetups, conference sessions and presentations.</sub>
    </td>
    <td width="33%" valign="top">
      <strong><a href="https://beinghumantester.com/posts">Posts</a></strong><br>
      <sub>Shorter notes and experiences.</sub>
    </td>
  </tr>
</table>

## Community

- Ministry of Testing — community participation and open-source chapter work. [Profile](https://www.ministryoftesting.com/p/ujjwal.singh)
- QA-Bash — Ambassador.
- Open-source testing projects, meetups and knowledge sharing.

## Elsewhere

<p align="center">
  <a href="https://beinghumantester.com/">beinghumantester.com</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/BeingHumanTester/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@BeingHumanTester/">YouTube</a> &nbsp;·&nbsp;
  <a href="mailto:automatealchemist@gmail.com">Email</a>
</p>

<p align="center"><sub>Being Human Tester</sub></p>
