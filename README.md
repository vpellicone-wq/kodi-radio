# Philadelphia radio for Kodi (IPTV Simple Client)

An M3U playlist of Vincent’s local Philadelphia-market stations, for [PVR IPTV Simple Client](https://kodi.wiki/view/Add-on:PVR_IPTV_Simple_Client). Every stream in `philly-radio.m3u` was checked on **December 6, 2026** (America/New_York): the official URL returned an audio content-type and live audio. Logos are official station art, hosted here as 512px PNGs.

Load the playlist from the GitHub raw URL, or use the Music-section `.strm` files (with matching `.png` logos) from GitHub Pages.

In the Music folder, the Radio widget, and the M3U (`tvg-chno` 1–27), stations are listed by frequency: FM ascending from 88.5 to 107.9, then AM ascending (1060, 1210). Filenames start with the frequency (or `AM ` for the AM stations) so Kodi’s natural/alphanumeric sort keeps that order. No zero-padding is used.

## Stations

### News & Sports

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| AM 1060 KYW Newsradio | 1060 AM (also 103.9 FM) | KYW | All-news |
| AM 1210 WPHT | 1210 AM | WPHT | Talk |
| 94.1 WIP | 94.1 FM | WIP-FM | Sports talk |
| 97.5 The Fanatic | 97.5 FM | WPEN | Sports talk |

### Rock & Alternative

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| 93.3 WMMR | 93.3 FM | WMMR | Rock |
| 100.7 WZXL | 100.7 FM | WZXL | Mainstream rock (Wildwood / South Jersey) |
| 102.9 WMGK | 102.9 FM | WMGK | Classic rock |
| 104.5 ALT | 104.5 FM | WRFF | Alternative |

### Pop, Hip-Hop, R&B & Country

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| 92.5 XTU | 92.5 FM | WXTU | Country |
| 95.7 BEN FM | 95.7 FM | WBEN-FM | Adult hits |
| 96.5 US | 96.5 FM | WCUS | Country |
| 98.9 Power 99 | 98.9 FM | WUSL | Rhythmic CHR |
| 100.3 WRNB | 100.3 FM | WRNB | Urban adult contemporary |
| 101.1 B101 | 101.1 FM | WBEB | Adult contemporary |
| 105.3 WDAS-FM | 105.3 FM | WDAS-FM | Urban adult contemporary |

### Classic Hits

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| 98.1 BIG WOGL | 98.1 FM | WOGL | Classic hits |

### Spanish & Tropical

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| 106.1 Rumba | 106.1 FM | WUMR | Spanish CHR |

### Public & College

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| 88.5 WXPN | 88.5 FM | WXPN | Triple-A / public |
| 89.5 WSOU | 89.5 FM | WSOU | College metal (Seton Hall, South Orange, NJ) |
| 89.7 WGLS Rowan Radio | 89.7 FM | WGLS | College (Rowan University) |
| 89.7 WRDV | 89.7 FM | WRDV | Public oldies / big band (Warminster) |
| 90.1 WRTI Classical | 90.1 FM (also 97.1 W246AQ Doylestown) | WRTI | Classical (24-hour stream) |
| 90.1 WRTI Jazz | 90.1 FM (also 97.1 W246AQ Doylestown) | WRTI | Jazz (24-hour stream) |
| 90.5 The Night | 90.5 FM | WBJB | Public / adult alternative (Brookdale) |

### Christian & Gospel

| Station | Frequency | Call sign | Format |
| --- | --- | --- | --- |
| 99.5 WVCW VCY America | 99.5 FM | WVCW | Christian (VCY America) |
| 106.9 K-LOVE | 106.9 FM | WKVP | Contemporary Christian (K-LOVE) |
| 107.9 WPPZ Praise | 107.9 FM | WPPZ | Urban gospel |

## Add the playlist in Kodi

1. Install **PVR IPTV Simple Client** if it is not already installed (Add-ons → Install from repository → PVR clients).
2. Go to **Add-ons → My add-ons → PVR clients → PVR IPTV Simple Client → Configure**.
3. On the **General** tab:
   - **Location:** Remote path (Internet address)
   - **M3U playlist URL:** `https://raw.githubusercontent.com/vpellicone-wq/kodi-radio/main/philly-radio.m3u`
4. OK / Enable the add-on, then look for **Radio** in the Kodi main menu (not only TV).

To test the file on this machine before publishing, you can instead set Location to **Local path** and point it at `philly-radio.m3u`.

## Notes on current branding

- **US 96.5** is current. On October 19, 2026 the station flipped from hot AC (“The New 96.5” / WTDY-FM) to country and changed calls to **WCUS**. Older `audacy-wtdyfmaac-*` stream mounts now 404; the playlist uses the working `audacy-wcusfmaac-imc` mount. Stream metadata identifies it as “US 96.5”. Do not add a second 96.5 entry for WTDY.
- **BIG 98.1 WOGL** is the current Audacy branding (the stream’s icy-name may still say “98.1 WOGL”).
- **Rumba 106.1** (WUMR) is the current iHeart branding and format (Spanish CHR). The stream’s icy-name may still say “106.1 The Breeze,” the pre-2022 name; that metadata looks stale. The official iHeart site and API still present it as Rumba 106.1.
- **100.7 WZXL** (“South Jersey’s Rock Station,” Wildwood) is the current iHeart station. It is not on 95.3.
- **99.5 WVCW** is the current 99.5 FM signal (VCY America). Mix 99.5 WJBR left 99.5 in October 2023 (it moved to 95.7 HD2). No working public WJBR stream was found (StreamTheWorld WJBR mounts 404; wjbr.com redirects to BEN FM), so WJBR is not in the playlist.
- **103.9 WPHI** is a KYW Newsradio simulcast. It is not listed separately; KYW’s official logo already reads “1060 AM • 103.9 FM.”
- **WRTI** offers two official 24-hour streams (Classical and Jazz) from wrti.org, not a single simulcast. 97.1 W246AQ in Doylestown is a WRTI translator.
- **105.3 WDAS-FM** is listed once.
- **Alt 104.5** (WRFF) is the current name (it was Radio 104.5 until 2020). The iHeart stream still sends the icy-name `Radio 104.5`; the audio is the Alt 104.5 station.
- **B101** uses the year-round official Audacy logo (not a seasonal Christmas square). Stream metadata currently says “Philly's B101.1”.
- The WDAS-FM iHeart stream’s icy-name is “105.3 WDAS FM”. It still carries a leftover icy-description of `WISX-HD2`; the stream itself is WDAS-FM.

Commercial streams (Audacy Amperwave, Beasley/Triton StreamTheWorld, iHeart Revma, Urban One StreamTheWorld, K-LOVE EMF Maestro) use stable redirect URLs. Do not paste temporary session-id hosts from a redirect into the playlist; those change.

If a station goes silent later, the owner may have rotated the mount. Re-check the station site and confirm with `curl` before replacing a URL.

## Music source (Kodi Music > Files)

The same stations are also available as individual `.strm` files (with matching official logo PNGs) for Kodi's Music section:

`https://vpellicone-wq.github.io/kodi-radio/music/`

The Music-section file list can also use `music/stations.m3u`, a playlist of the same stations with clean titles (no file extension) in that frequency order. On the Fire TV Cube, the Altus Radio widget and the Music source point at a local copy of this playlist (`/storage/emulated/0/Kodi/radio/philly-radio.m3u`) so each station appears once, with its logo from a sidecar `.tbn` next to the `.strm` file.

In Kodi go to **Music → Files → Add music…**, enter that URL, and name the source **Philly Radio**.

On the Fire TV Cube, a local copy of the `.strm` files plus same-basename `.tbn` logos also lives at `/storage/emulated/0/Kodi/radio/` so the Altus Radio widget can show real station art (Kodi 22 skips sidecar thumbs on HTTPS internet streams).

The IPTV playlist at the raw GitHub URL above is unchanged in purpose and also includes the new stations.
