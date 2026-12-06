# Philadelphia radio for Kodi (IPTV Simple Client)

An M3U playlist of Vincent’s 12 local Philadelphia-market stations, for [PVR IPTV Simple Client](https://kodi.wiki/view/Add-on:PVR_IPTV_Simple_Client). Every stream in `philly-radio.m3u` was checked on **December 6, 2026** (America/New_York): HTTP 200 with an audio content-type, and `ffprobe` confirmed a live AAC audio stream. Logos were also checked over HTTPS.

This repo is meant to be hosted on GitHub so Kodi can load the **raw** playlist URL. Nothing has been pushed yet.

## Stations

### News & Sports

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| KYW Newsradio 1060 AM | 1060 AM (also 103.9 FM) | KYW | All-news |
| WPHT 1210 AM | 1210 AM | WPHT | Talk |
| 94.1 WIP | 94.1 FM | WIP-FM | Sports talk |
| 97.5 The Fanatic | 97.5 FM | WPEN | Sports talk |

### Rock & Alternative

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| 93.3 WMMR | 93.3 FM | WMMR | Rock |
| 102.9 WMGK | 102.9 FM | WMGK | Classic rock |
| Alt 104.5 | 104.5 FM | WRFF | Alternative |

### Pop, Hip-Hop, R&B & Country

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| 92.5 XTU | 92.5 FM | WXTU | Country |
| 95.7 BEN FM | 95.7 FM | WBEN-FM | Adult hits |
| US 96.5 | 96.5 FM | WCUS | Country |
| B101 101.1 | 101.1 FM | WBEB | Adult contemporary |
| 105.3 WDAS-FM | 105.3 FM | WDAS-FM | Urban adult contemporary |

## Add the playlist in Kodi

1. Install **PVR IPTV Simple Client** if it is not already installed (Add-ons → Install from repository → PVR clients).
2. Go to **Add-ons → My add-ons → PVR clients → PVR IPTV Simple Client → Configure**.
3. On the **General** tab:
   - **Location:** Remote path (Internet address)
   - **M3U playlist URL:** the GitHub raw URL for `philly-radio.m3u`, for example  
     `https://raw.githubusercontent.com/<user>/<repo>/main/philly-radio.m3u`
4. OK / Enable the add-on, then look for **Radio** in the Kodi main menu (not only TV).

To test the file on this machine before publishing, you can instead set Location to **Local path** and point it at `philly-radio.m3u`.

## Notes on current branding

- **US 96.5** is current. On October 19, 2026 the station flipped from hot AC (“The New 96.5” / WTDY-FM) to country and changed calls to **WCUS**. Older `audacy-wtdyfmaac-*` stream mounts now 404; the playlist uses the working `audacy-wcusfmaac-imc` mount. Stream metadata identifies it as “US 96.5”.
- **Alt 104.5** (WRFF) is the current name (it was Radio 104.5 until 2020). The iHeart stream still sends the icy-name `Radio 104.5`; the audio is the Alt 104.5 station.
- **KYW Newsradio** is 1060 AM and is also simulcast on 103.9 FM (WPHI).
- **B101** stream metadata currently says “Philly's B101.1”.
- The WDAS-FM iHeart stream’s icy-name is “105.3 WDAS FM”. It still carries a leftover icy-description of `WISX-HD2`; the stream itself is WDAS-FM.

Commercial streams (Audacy Amperwave, Beasley/Triton StreamTheWorld, iHeart Revma) use stable redirect URLs. Do not paste the temporary `prod-…amperwave.net` or `NNNNN.live.streamtheworld.com` hosts from a redirect into the playlist; those change.

If a station goes silent later, the owner may have rotated the mount. Re-check the station site or World Radio Map, and confirm with `curl` / `ffprobe` before replacing a URL.

## Music source (Kodi Music > Files)

The same 12 stations are also available as individual `.strm` files for Kodi's Music section:

`https://vpellicone-wq.github.io/kodi-radio/music/`

In Kodi go to **Music → Files → Add music…**, enter that URL, and name the source **Philly Radio**.
The IPTV playlist at the raw GitHub URL above is unchanged.

