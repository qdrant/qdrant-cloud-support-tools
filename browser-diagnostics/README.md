# Collect browser diagnostics

Follow the instructions for the information Qdrant Support requested in your ticket.

- [Capture a Console error](#capture-a-console-error)
- [Capture a HAR file](#capture-a-har-file)

## Capture a Console error

1. Open the affected page in Qdrant Cloud.
2. Right-click the page, select **Inspect**, and open the **Console** tab.
3. Reproduce the issue and take a screenshot of the relevant error.
4. Crop or redact any sensitive information visible in the screenshot.
5. Attach the screenshot to your support ticket. Include the date, time, and time zone of the failure, for example `2026-12-17 10:45 UTC+01:00`.

## Capture a HAR file

A HAR (HTTP Archive) file records network requests, responses, and timings to help Qdrant Support investigate browser issues.

### Google Chrome and Microsoft Edge (recommended)

1. Open the affected page in Qdrant Cloud.
2. Right-click the page, select **Inspect**, and open the **Network** tab.
3. Click **Clear network log** to remove previously recorded requests from the list.
4. If the issue involves redirects or page reloads, enable **Keep log** or **Preserve log**.
5. Reproduce the issue with DevTools open.
6. Click **Export HAR (sanitized)** in the Network toolbar and save the `.har` file.

![Chrome Network toolbar with Clear network log highlighted on the left and Export HAR (sanitized) highlighted on the right](chrome-network.png)

> [!IMPORTANT]
> The sanitized export removes the `Authorization`, `Cookie`, and `Set-Cookie` headers. Review the saved file locally for other sensitive information in URLs, headers, and request or response bodies. Remove any sensitive information before attaching the file to your support ticket.

[Chrome DevTools](https://developer.chrome.com/docs/devtools/network/reference/#save-all-network-requests-to-a-har-file) · [Microsoft Edge DevTools](https://learn.microsoft.com/en-us/microsoft-edge/devtools/network/reference#save-all-network-requests-to-a-har-file)

### Firefox and Safari

If possible, reproduce the issue in Chrome or Edge to use the built-in sanitized export.

For issues specific to Firefox or Safari, follow the browser instructions below. Review the file locally and remove any sensitive information, including authentication headers and cookies, before attaching it to your support ticket.

[Firefox Network Monitor](https://source.firefox.dev/docs/devtools-user/network_monitor/request_list/) · [Safari Web Inspector](https://webkit.org/web-inspector/network-tab/#sharing)
