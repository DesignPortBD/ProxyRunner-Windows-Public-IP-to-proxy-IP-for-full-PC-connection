# ProxyRunner-Windows-Public-IP-to-proxy-IP-for-full-PC-connection
Windows application that routes full-PC network traffic through an authorized SOCKS5 or HTTP proxy using a secure TUN-based connection.


Build an open-source Windows 10/11 desktop application named “Proxy Runner”.

Goal:
Route all network traffic from the Windows PC through a user-provided proxy server so websites see the proxy’s public IP instead of the PC’s original public IP.

Requirements:
- Support SOCKS5 and HTTP/HTTPS CONNECT proxies.
- Accept proxy host/IP, port, username, and password.
- Provide Connect, Disconnect, Test Proxy, and Check IP buttons.
- Show original public IP and active proxy public IP.
- Route the entire PC through the proxy using a TUN adapter or Windows Filtering Platform—not only Windows system proxy settings.
- Handle TCP, UDP when supported, DNS, and IPv6 safely.
- Prevent DNS and IPv6 leaks.
- Include an optional kill switch if the proxy disconnects.
- Restore all routes, DNS settings, and adapters on disconnect, app crash, or uninstall.
- Run required networking operations with administrator privileges.
- Store credentials securely using Windows Credential Manager or DPAPI.
- Never log passwords or sensitive traffic.
- Include connection status, traffic counters, diagnostic logs, and clear error messages.
- Do not implement proxy harvesting, credential interception, traffic inspection, or security bypasses.

Preferred stack:
- C# with .NET 8 and WPF or WinUI 3.
- Use a maintained open-source tunneling component such as sing-box, tun2socks, or an equivalent audited library.
- Do not write a custom network driver unless absolutely necessary.

Deliverables:
- Clean project structure and documented architecture.
- Complete source code and build instructions.
- Unit tests for configuration, process management, and cleanup.
- GitHub Actions workflow that builds and tests the project.
- README explaining setup, administrator requirements, supported proxy types, limitations, DNS-leak testing, and safe usage.
- MIT license.
- Start by proposing the architecture and implementation phases before generating code.
