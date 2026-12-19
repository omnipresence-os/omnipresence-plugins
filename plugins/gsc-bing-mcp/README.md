# GSC Bing MCP

Google Search Console and Bing Webmaster Tools in one MCP server, with analysis tools such as striking distance, content decay and keyword cannibalization. Free and open source: https://github.com/omnipresence-os/gsc-bing-mcp

Sign in with Google (read-only Search Console access by default) and, if you want Bing data, with Microsoft or a Bing API key. Most tools only read your data.

## What it can do in your name

Your assistant will ask before it uses any of these. Google write tools also ask you to grant write access the first time one is used.

**Submits to Google and Bing**
- Submit a sitemap to Google or Bing.
- Submit URLs or page content to Bing for crawling, or ask Bingbot to fetch a URL now.

**Changes your Search Console and Bing Webmaster Tools settings**
- Add a property or site to your account, and ask Bing to check its verification.
- Add a connected page, overwrite Bing crawl settings, add or switch URL normalization parameters, and set country or region targeting in Bing.

**Deletes**
- Disconnect: revokes this server's access at Google and deletes your stored credentials and your account on this server.

On the hosted server that is the only tool that deletes anything. The tools that remove sites or sitemaps, block URLs, submit site moves, or grant and remove other users' access are switched off, and so are Google Indexing API tools. They exist only when you run the server yourself and turn them on.

It cannot send email or messages, publish content, or make payments.

## Links

- Server: `https://mcp.getomnipresence.com/gsc-mcp` (sign in through your browser on first use)
- Full tool list and self-hosting: https://github.com/omnipresence-os/gsc-bing-mcp
- Support: https://github.com/omnipresence-os/gsc-bing-mcp/issues
- Privacy: https://mcp.getomnipresence.com/privacy
