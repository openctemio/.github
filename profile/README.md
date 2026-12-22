<p>
<a href="https://openctem.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img alt="OpenCTEM. See what an attacker would use first. Scope, discover, prioritize, validate, mobilize." src="assets/hero-light.svg" width="100%">
  </picture>
</a>
</p>

OpenCTEM is an open-source platform for continuous threat exposure management. You run it yourself. It keeps track of what you own, finds what is exposed, tells you what to fix first, and closes a finding only when there is proof that the fix worked.

**[Install it](https://docs.openctem.io)** &nbsp;&nbsp; [Read the docs](https://docs.openctem.io) &nbsp;&nbsp; [See the product](https://openctem.io/product) &nbsp;&nbsp; [Browse the code](https://github.com/openctemio/openctem)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/console-dark.png">
  <img alt="The OpenCTEM dashboard with example data: findings flow from scanners through open findings by priority to outcomes" src="assets/console-light.png" width="100%">
</picture>

## Where to look

| You want to | Start here |
|---|---|
| Run the platform | [openctem](https://github.com/openctemio/openctem), with [Helm charts](https://github.com/openctemio/helm-charts) for Kubernetes and [Ansible](https://github.com/openctemio/openctem-ansible) for a single server |
| Scan from inside your network | [sensor](https://github.com/openctemio/sensor), and [connector-tenable](https://github.com/openctemio/connector-tenable) for Tenable Security Center |
| Scan code in your pipelines | [ci](https://github.com/openctemio/ci) for GitHub and GitLab, with our tested [SAST rules](https://github.com/openctemio/sast-rules) |
| Connect your own tool | [sdk-go](https://github.com/openctemio/sdk-go) and [ctis](https://github.com/openctemio/ctis), the open format for assets, findings and SBOMs |
| Ask questions with your AI assistant | The platform's own [MCP server](https://docs.openctem.io/api/mcp): the assistant sees only what you may see |
| Use the data feeds | [vulnfeed](https://github.com/openctemio/vulnfeed) for vulnerabilities, [programfeed](https://github.com/openctemio/programfeed) for public disclosure programs; both are signed |

## Take part

Report a bug or ask for a feature in the [issues](https://github.com/openctemio/openctem/issues). To send a change, read the [contributing guide](https://github.com/openctemio/.github/blob/main/CONTRIBUTING.md) first.

Found a security problem? Write to **security@openctem.io** or use private vulnerability reporting on GitHub. Please do not open a public issue for it.
