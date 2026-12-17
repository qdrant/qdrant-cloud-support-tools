# Capture a HAR

A HAR (HTTP Archive) records browser network requests, responses, and timings. Qdrant Support can use it to investigate issues you reproduce in your browser.

## Chrome and Edge

1. Open the affected page and select **Network** in DevTools.
2. Clear the request list. Enable **Preserve log** if the issue involves navigation or redirects.
3. Reproduce the issue and click **Export HAR (sanitized)** in the Network toolbar.
4. Review the file locally before attaching it to your Qdrant Support ticket. The export strips `Authorization`, `Cookie`, and `Set-Cookie` headers. Custom API key headers, URL parameters, and request or response bodies can still contain secrets or customer data. Remove any sensitive values before sharing.

[Chrome DevTools](https://developer.chrome.com/docs/devtools/network/reference/#save-all-network-requests-to-a-har-file) · [Microsoft Edge DevTools](https://learn.microsoft.com/en-us/microsoft-edge/devtools/network/reference#save-all-network-requests-to-a-har-file)

## Firefox and Safari

Firefox documents **Save All As HAR** and Safari documents **Export** in the **Network** panel. Treat these exports as sensitive. If you can reproduce the issue in Chrome or Edge, use the sanitized export there. For issues specific to Firefox or Safari, review and remove credentials and customer data from the HAR locally before sharing it.

[Firefox Network Monitor](https://source.firefox.dev/docs/devtools-user/network_monitor/request_list/) · [Safari Web Inspector](https://webkit.org/web-inspector/network-tab/#sharing)
