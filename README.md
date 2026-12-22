# Home Pi-hole Blocklist

A custom, auto-updating list of ad, tracker and telemetry domains for Luan's home Pi-hole setup. It is kept deliberately conservative: it avoids domains that would break YouTube, Google services, streaming playback, Apple/iCloud, Microsoft sign-in or Windows Update, shopping, or banking.

## Subscribe URL

Add this URL as an adlist on each Pi-hole (**Lists** / **Adlists** in the Pi-hole v6 web interface, then update Gravity):

```
https://raw.githubusercontent.com/r3dfenix84/home-pihole-blocklist/main/blocklist.txt
```

Both Pi-holes (`10.10.20.11` and `10.10.20.12`) subscribe to this same URL, so a change committed here reaches both of them on their next Gravity update.
