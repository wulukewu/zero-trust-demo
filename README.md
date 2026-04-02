# Zero Trust Demo

A minimal local web service to demonstrate Cloudflare Zero Trust Tunnels. 
This demo shows how to securely expose an internal server to the internet without opening any firewall ports.

## Quick Start

**1. Start the Local Server**
Run the following command to start the Python HTTP server on port 8080:
```bash
python3 -m http.server 8080
```

**2. Expose via Cloudflare Tunnel**
- Go to your Cloudflare Zero Trust Dashboard.
- Create a new Tunnel and run the provided `cloudflared` installation command in a new terminal window.
- Route a public hostname (e.g., `demo.yourdomain.com`) to the local service at `http://localhost:8080`.

**3. Verify**
Visit your public hostname in a browser. The internal page will be securely accessible via a private tunnel with HTTPS enabled.