# Free streaming catalog plan

Toni Live TV will use only streams that are publicly offered by broadcasters or catalogs that explicitly permit free access. It will not bundle paid-channel credentials, scraped subscription APIs, or unauthorized sports/movie streams.

## Live TV starter sources

These are public M3U playlists maintained by the community project [iptv-org/iptv](https://github.com/iptv-org/iptv). The project publishes playlists grouped by country and category. Stream availability, geographic restrictions, and playback compatibility can vary.

| Catalog | Playlist URL | Notes |
| --- | --- | --- |
| United States | https://iptv-org.github.io/iptv/countries/us.m3u | US channels |
| Sports channels | https://iptv-org.github.io/iptv/categories/sports.m3u | Sports-themed channels; not a promise of access to paid live matches |
| Movies channels | https://iptv-org.github.io/iptv/categories/movies.m3u | Linear channels that show movies; not an on-demand movie library |
| Series channels | https://iptv-org.github.io/iptv/categories/series.m3u | Linear channels that show series; not an on-demand episode library |

Source documentation: https://github.com/iptv-org/iptv/blob/master/docs/playlists.md and https://github.com/iptv-org/iptv/blob/master/PLAYLISTS.md.

## On-demand movies and series

Live M3U channel lists must not be presented as an on-demand movie/series catalog. On-demand titles should be added only from providers that publish an authorized playback interface or from individual works whose metadata clearly permits redistribution/streaming (for example, verified public-domain or Creative Commons items).

Do not scrape paid services or embed undocumented private APIs. Do not label a title "free" merely because a URL happens to play.

## Integration requirements

1. Add opt-in starter playlist presets in the app's source-management flow.
2. Show the source name and attribution before the user adds it.
3. Keep the source removable and refreshable like any other remote M3U playlist.
4. Clearly distinguish live genre channels from on-demand movies and episodes.
5. Add an on-demand catalog only after its rights and playback method have been verified.
6. Test stream parsing and playback in the desktop app and PWA; a public playlist may contain streams that are blocked by CORS or geo-restrictions in a browser.

## Current scope

This document records verified starter playlist locations and the safe integration requirements. It does not claim that the presets are already wired into the application UI, nor that every listed stream is always online or playable.
