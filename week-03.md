# Week 3 — Networking, the Internet, and the Web

## Accomplishments

- Drew how packets travel from my computer to another host, identified my private IPv4 address and default gateway, and explained how my router uses NAT.
- Tested reachability to my router and used `nslookup` and `tracert` to see what happens beyond my local network.
- Read browser requests in Chrome DevTools, compared two page loads, and checked the certificate for `example.com`.
- Finished my first-visit website diagram and explanation and gave the five-observation walkthrough on November 30.
- Passed the Phase 1 checkpoint with 27/30 and reviewed hardware, operating systems, and the networking questions I missed.

## Reflections

### November 30 — Walking through a first visit to pepsi.com

I followed the trip from typing the address to seeing the page. The browser needs an address from DNS, then it can connect. In the TCP-based HTTPS sequence I drew, TCP provides reliable, ordered delivery and TLS authenticates the server and encrypts the exchange. The browser requests the main HTML and makes more requests as it discovers the resources it needs to render the page.

1. **Router reachability.** My ping to the default gateway showed 4 ms minimum, 8 ms maximum, 6 ms average, and 0% packet loss. That showed my computer could reach my router for that test.
2. **DNS.** With `nslookup example.com`, I identified the resolver that answered and distinguished it from the destination address returned for the hostname.
3. **Route trace.** With `tracert example.com`, one probe timed out, a later hop replied, and the destination answered at hop 7. The timeout showed a missing probe reply. The later replies gave me evidence that the trace could continue.
4. **Web request.** Chrome DevTools showed `GET`, `200 OK`, and type `document` for the main `example.com` response. I saw 3 request entries for `example.com` and 99 for `pepsi.com` in those captures. I also investigated a `307` internal HTTPS upgrade using the `HttpsUpgrades` header. The browser lab wrap-up was 3/3 after corrections.
5. **Certificate.** I checked the hostname `example.com`, the issuer **Cloudflare TLS Issuing ECC CA 3**, and the expiration date **February 22, 2027**. Those checks helped me explain how the browser authenticates the connection to the hostname.

**Final diagram** · [IMG_4254.jpg](https://drive.google.com/file/d/1DEPbcioycML7_iQaC07-dvYevW1o9YeN/view?usp=drivesdk) (private evidence)

**My final website explanation**

> You first enter your domain name into your browser on your computer. The computer sends out the DNS question through your router and internet. The question arrives at the DNS resolver which is commonly on your ISP DNS server. The ISP's DNS server replies back the answer (or Public IP address). The browser then establishes a connection, using the web servers public IP address, with the domain's web server using your router and the internet. The browser then uses the browser's TLS handshake and certificate validation to verify that the server's certificate is trusted, not expired, and covers the hostname you're visiting. Once that is confirmed, the browser sends an http request, using GET, to the server and the server returns an http response. The HTTP response contains 200 OK status code and the domain's main HTML document, and if needed, will make multiple requests to receive all the resources it requires. When the browser receives everything, it must then then render the data to display on your web browser.

## Checkpoint

I passed the closed-notes Phase 1 assessment on November 29, 2026, with **27/30 (90%, A−)**. My follow-up practice covered choosing a DNS tool, interpreting a route trace, and explaining the separate jobs of TCP and TLS. I use `nslookup` when the question is about name resolution, and I read the replies after a timed-out hop before drawing a conclusion about the route.

## Additional Thoughts

The hardest part was keeping similar acronyms straight when I learned several at once. Once I gave each one a word for its job, I could reach for the right term more easily. DNS means resolve, TCP means reliability, TLS means security, and TTL means limit. I also want to be more precise about what I saw in a tool and what I can conclude from it.

I’m more confident explaining the steps behind things I take for granted, from turning on a computer to watching a video on YouTube. It’s amazing how much work from past generations made those ordinary moments possible. I can now follow more of the journey from the 0s and 1s to what I actually see on the screen.

- **My first course outside the roadmap**

I completed *Learning PowerShell* on LinkedIn Learning and earned my first certificate of completion. It was the first course I finished outside my IT training roadmap. The course ran 1 hour and 23 minutes, and I finished it on November 29, 2026, Pacific time (November 30 on the certificate, which uses UTC).

[View my Learning PowerShell certificate of completion (private image)](https://drive.google.com/file/d/1CJFjyQGVi64e_bkHlgK-FO-wrJ6gjSX7/view?usp=drivesdk)
