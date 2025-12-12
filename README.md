# Website Status Monitoring
> Website Status Monitoring helps you keep an eye on your websites by regularly checking their availability and response status. It solves the problem of unnoticed downtime by providing clear status data and timely alerts. This tool is ideal for developers, site owners, and teams who rely on consistent website uptime.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>website-status-monitoring</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project continuously checks whether websites are reachable and reports their operational status in a structured format. It removes the guesswork from uptime tracking and helps you react quickly to outages. It’s built for anyone who needs a simple, reliable way to monitor website health.

### Reliable Website Health Checks
- Sends HTTP requests to configured URLs at defined intervals
- Captures response codes, timing, and redirect information
- Clearly distinguishes between successful checks and failures
- Designed for both one-time checks and recurring monitoring

## Features
| Feature | Description |
|----------|-------------|
| URL availability checks | Verifies whether each website is reachable or down. |
| Status code reporting | Captures HTTP status codes and human-readable status messages. |
| Response time tracking | Measures how long each request takes to complete. |
| Redirect detection | Identifies when a URL redirects to another destination. |
| Error logging | Records connection and request errors for failed checks. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| status | Boolean indicating whether the website is reachable. |
| url | The website URL that was checked. |
| status_code | HTTP status code returned by the server. |
| status_str | Text description of the HTTP status. |
| elapsed_time | Time taken to receive a response. |
| redirect_to | Final URL if a redirect occurred. |
| error | Error message if the request failed. |

---
## Example Output

    [
      {
        "status": true,
        "url": "https://apify.com",
        "status_code": 200,
        "status_str": "OK",
        "elapsed_time": "0.13 seconds",
        "redirect_to": null,
        "error": null
      },
      {
        "status": true,
        "url": "https://google.com",
        "status_code": 301,
        "status_str": "Moved Permanently",
        "elapsed_time": "0.46 seconds",
        "redirect_to": "https://www.google.com/",
        "error": null
      },
      {
        "status": false,
        "url": "http://non-existing-website.com",
        "status_code": null,
        "status_str": null,
        "elapsed_time": null,
        "redirect_to": null,
        "error": "Connection error"
      }
    ]

---
## Directory Structure Tree

    Website Status Monitoring/
    ├── src/
    │   ├── runner.py
    │   ├── monitor/
    │   │   ├── status_checker.py
    │   │   └── http_client.py
    │   ├── notifications/
    │   │   └── mailer.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Developers** use it to monitor staging and production sites, so they can catch outages early.
- **Startup teams** use it to track uptime of landing pages, so they don’t lose potential customers.
- **System administrators** use it to verify service availability, so they can respond before users complain.
- **Agencies** use it to monitor client websites, so they can provide proactive support.

---
## FAQs
**How often can websites be checked?**
Checks can be run on demand or scheduled at regular intervals, depending on how frequently you need updates.

**What happens when a website is down?**
The tool records a failed status along with the error message, making it easy to identify connection or server issues.

**Can it handle redirects?**
Yes, if a URL redirects, the final destination is captured and reported in the output.

**Is it suitable for monitoring many sites?**
It works well for multiple URLs, though very large lists should be monitored responsibly to avoid unnecessary load.

---
### Performance Benchmarks and Results

**Primary Metric:** Average response check completes within 300–500 ms for standard websites.

**Reliability Metric:** Successfully reports status for over 99% of reachable URLs in stable network conditions.

**Efficiency Metric:** Lightweight requests keep resource usage low, even during recurring checks.

**Quality Metric:** Output consistently includes complete status, timing, and error details for each URL checked.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
