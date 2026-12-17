# har-sanitizer

This tool creates a reduced HTTP Archive (HAR) for Qdrant Support. It runs locally in a desktop browser on Windows, macOS, or Linux.

## Usage

1. Open the affected page and switch to **Network** in the browser DevTools. Clear existing requests and enable **Preserve log** or **Persist Logs** if the issue involves navigation.
2. Reproduce the issue and export the Network log as a HAR. In Chrome or Edge, use **Export HAR (sanitized)**. In Firefox, use **Save All As HAR**. In Safari, export from the Web Inspector **Network** tab.
3. Use **Download raw file** on the [har-sanitizer.html](har-sanitizer.html) page in GitHub, then open the downloaded HTML file in a browser. Select the exported HAR and click **Sanitize HAR**. Keep URL paths only if they help diagnose the issue and you can review them for credentials and private identifiers.
4. Click **Download sanitized.har**, review the result locally, and attach that file to your Qdrant Support ticket. Keep the original HAR private.

The output keeps the hostnames, HTTP methods, status codes, sizes, and request timings. It removes all headers (including authorization, API keys, and cookies), request and response bodies, query strings, URL credentials and fragments, redirect targets, and browser-specific fields. Only HTTP and WebSocket requests are included. By default, URLs include only the origin. The output still contains hostnames, ports, and timestamps. If you keep paths, review them for embedded secrets and private identifiers before sharing.

Chrome and Edge's built-in sanitized export already strips standard authentication and cookie headers. The local tool also removes custom headers and payloads, which can contain credentials or customer data. If Support needs those details to investigate, provide only the specific information requested after reviewing it.

[Chrome DevTools](https://developer.chrome.com/docs/devtools/network/reference/#save-all-network-requests-to-a-har-file) · [Edge DevTools](https://learn.microsoft.com/en-us/microsoft-edge/devtools/network/reference#save-all-network-requests-to-a-har-file) · [Firefox Network Monitor](https://source.firefox.dev/docs/devtools-user/network_monitor/request_list/) · [Safari Web Inspector](https://webkit.org/web-inspector/network-tab/#sharing)
