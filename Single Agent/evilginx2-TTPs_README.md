<!-- Original Repository Metadata
Repository: evilginx2-TTPs
URL: https://github.com/aalex954/evilginx2-TTPs
Stars: 144
Language: Go
Description: Reverse engineered to remove IOCs, added Exchange Online Protection IP blacklist and bing-bot user-agent blocking, DNS configuration and notes on usage.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 01:42:46
-->

# evilgx2-TTps (0⭐)

## 🌐 Repository Link  
https:// github.com/a alex95 4/ev ilginx 2-T TPs  

## 🧩 Category  
**Primary Cat egory: Single Ag ent**  
- Systems desig ned around a sin gle auton omous agen t or AI en tity  

## ✍️ Description  
This repository is a fork of `kgretz ky/evil gin x2`, which is a tool used for simulating phishing attacks and testing email security defenses. The project focuses on implementing various **TTPs** (Techniques, Tactics, Procedures) to enhance phishing simulations while evading detection mechanisms like **EOP (Exchange Online Protection)** and **SafeLinks**. Key features include **IOC (Indicators of Compromise) removal**, **custom blacklists**, **user-agent filtering**, and techniques to manipulate headers and domains to avoid detection.

## 📘 Paper Source  
No paper sour ce men tioned  

## 🔍 Method/ Approach  
The project modifies the original `evilgin x2` framework to improve stealth and evasion capabilities. Key modifications include:

- **IOC Removal**: Removes specific headers (`X-Ev ilgin x`) that contain encoded strings, which could trigger alerts in security systems.
- **Encryption & Decryption**: Uses bitwise XOR operations to encrypt and decrypt headers dynamically during runtime.
- Custom **blacklist management**: Includes a file listing Microsoft-owned IP addresses to block known EOP scanners.
- User-agent **filtering**: Allows customization of allowed user agents via regex patterns to avoid scanning by security tools.
- Additional **domain manipulation** techniques such as domain aging, site ranking, and cloudflare CAPTCHA handling to mimic legitimate traffic.

These changes aim to make phishing simulations more realistic and harder to detect by modern email security systems.

## 💡 How to U se  
### Installation & Setup  
1. Clone the repository:
   ```bash
   git clone https:// github .com/a alex 955/evil ginx2 -TT Ps.git
   ```
2. Copy the `blacklist.txt` file to the `~/.ev ilg inx/` directory:
   ```
   cp Custom/blacklist .txt ~/.evilginex/
   ```
3. Download the latest Microsoft IP range file:
  ```bash 
   wget https://git hub.com/a a lex95 /MS FT-IP-Tr acker/releases/latest/download /msft_ asn_ip_rang es.txt
   ```

### Usage Examples  
- Edit lure configurations with user-agent filters:
  ```bash 
  lures edit "<lure_id>" ua_filter "^.*(Windows NT|Macint osh).*$"
  ```
- Remove IOC headers by modifying the proxy logic in `core/http_proxy.g o`.

## 🖋️ Citation  
No citation provid ed  

---  
*Note: This project appears to be a security research tool focused on ethical hacking and penetration testing. Always ensure compliance with legal and ethical standards when using such tools.*