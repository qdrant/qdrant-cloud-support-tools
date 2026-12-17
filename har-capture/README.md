# Capture a HAR

A HAR (HTTP Archive) records browser network requests, responses, and timings. Qdrant Support can use it to investigate issues you reproduce in your browser.

## Chrome and Edge

1. Open the Qdrant Cloud page where you see the issue. Right-click the page, choose **Inspect**, and select the **Network** tab.
2. Click **Clear** in the Network toolbar to empty the list of recorded requests. If reproducing the issue involves a reload, navigation, or a redirect, turn on **Preserve log**.
3. With DevTools open, repeat the steps that trigger the issue.
4. In the Network toolbar, click **Export HAR (sanitized)** and save the `.har` file. This export removes the `Authorization`, `Cookie`, and `Set-Cookie` headers from the saved file, including any sign-in token or session cookie carried by those headers.
5. Review the saved HAR locally. Remove any sensitive data that remains, such as API keys in custom headers or secrets in URLs or request and response bodies. Attach the reviewed file to your Qdrant Support ticket.

[Chrome DevTools](https://developer.chrome.com/docs/devtools/network/reference/#save-all-network-requests-to-a-har-file) · [Microsoft Edge DevTools](https://learn.microsoft.com/en-us/microsoft-edge/devtools/network/reference#save-all-network-requests-to-a-har-file)

## Firefox and Safari

Firefox documents **Save All As HAR** and Safari documents **Export** in the **Network** panel. Treat these exports as sensitive. If you can reproduce the issue in Chrome or Edge, use the sanitized export there. For issues specific to Firefox or Safari, review and remove credentials and customer data from the HAR locally before sharing it.

[Firefox Network Monitor](https://source.firefox.dev/docs/devtools-user/network_monitor/request_list/) · [Safari Web Inspector](https://webkit.org/web-inspector/network-tab/#sharing)
