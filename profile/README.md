# Modus

Modus makes the primitives AI needs to generate software for local service businesses.

https://buildmod.us

## Open standards

- [Open Service Profile](https://github.com/buildmodus/open-service-profile):
  how a local service business describes itself and accepts booking requests
  from AI agents. Spec, JSON Schemas, examples.

## For AI agents

AI agents can read and use buildmod.us directly:

- MCP server: https://buildmod.us/.well-known/mcp/server-card.json
- A2A agent card: https://buildmod.us/.well-known/agent-card.json
- API catalog: https://buildmod.us/.well-known/api-catalog
- Agent skills: https://buildmod.us/.well-known/agent-skills/index.json
- llms.txt: https://buildmod.us/llms.txt

## Tools

- [Repair Auditor](https://repairauditor.app): checks open repair orders
  against a shop's own rules and flags what doesn't match.
- [Repair Explainer](https://repairexplainer.app): a free phone app for
  technicians. It puts the tech's video of the repair together with an
  explainer, ready to text to the customer.
