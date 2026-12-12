# UnlimitedBD Grafana MCP

Created and owned by Shoukhin.

Provide a read-only local MCP interface for Grafana service health and a bounded dashboard inventory summary.

## Install and use

Create a new Python virtual environment and install the pinned SDK using `python -m pip install -r requirements.txt`. Test the synthetic fixture first. The program speaks MCP over stdio, not HTTP.

```sh
python server.py --fixture example-fixture.json
python -m unittest -v
```

For an authorized real deployment, replace the fixture option with --origin with the operator-selected root origin; use HTTPS with valid certificates for remote services. Do not put secrets in command-line arguments, source code or repository files. Configure only a least-privilege read-only account and trust the client that launches the server. No redirect following or remote listener is implemented.

## Tools

- `read_grafana_health`: Read service version and declared database health. No arguments.
- `summarize_dashboard_page`: Count dashboard entries in a bounded search page. No arguments.

## AI integration

Input: Operator-selected Grafana root origin and optional read-only service-account token in GRAFANA_TOKEN, or a synthetic fixture.

Output: Grafana version and database health, plus count of dashboard search entries in the first bounded page. Does not expose dashboard titles, queries or data sources.

Limitations: Uses Grafana legacy health and folder/dashboard search endpoints; these are deprecated in Grafana 13 and may be unavailable on later installations. Search returns at most 1000 visible dashboards, not a complete count if the page is full. No writes, queries against data sources, anonymous public deployment or arbitrary URLs. Live authentication and API compatibility are deployment-specific.

Core tests include synthetic fixtures and fixed-method/endpoint policy. Full MCP protocol tests require the pinned SDK. Read-only annotations are advisory. No live production deployment or hosted ChatGPT/Claude connection has been provisioned. Do not publish local diagnostics or access secrets.

[project-metadata.json](project-metadata.json) · [llms.txt](llms.txt)

## Search topics

#Mcp #Grafana #Monitoring #Dashboards #Observability #RestApi #Python #UnlimitedbdLabs #Automation #OpenSource

## License

MIT. See LICENSE. The SDK and its dependencies retain their licenses.
