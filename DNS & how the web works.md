DNS - we know that this is the naming mechanism.
The DNS server should be distributed
So it is in an heirachical layer
Root servers -> Top down layer  servers -> authorative servers 
Where each servers are replicated. 

When a user types www.google.com. To start the network the host should know the IP address of this site. 

The browser checks its cache first. If there’s a cache miss, it must find the IP address.

DNS lookup begins (think of it as looking up a phone number). The request goes through different DNS servers (root, TLD, and authoritative). Finally, the IP address is retrieved.

Then it will start a HTTP connection using that IP address. 
A TCP connection is established using a 3 way handshake 
Once the connection is establised an http conneciton is open and then it sends HTML, CSS and JS files. 
The browser process these files. It parses the HTML document and creates DOM and CSSOM trees.
The browser executes the JavaScript and renders the page through various steps (tokenizer, parser, render tree, layout, and painting). 

![[Pasted image 20260519212435.png]]

Failure modes 
Propagation Delay: 
- When DNS changes (new IP), not updated everywhere immediately
- Caused by cached TTL across servers
- Can take minutes to 48 hours
DDOs  attack:
  - Attackers flood DNS servers with requests
    Result:
    - domain becomes unreachable
    - resolution fails or slows down

  Mitigation: 
- caching
- rate limiting
- CDN-based DNS (Cloudflare, etc.)
CDN based is nothing but routing the user to the nearest edge server instead to the central server
