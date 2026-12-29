# Publishing a list of radio streams: legal risk

Researched 2026-12-29 for a free, non-commercial, open-source player and station list. EU law is examined first,
and Portuguese law because several stations are Portuguese. **This is not legal advice**; it is an engineer's
reading of the sources below.

## Conclusion

- **Low risk** if the list links only to official public streams that broadcasters offer without access
  restrictions. Under EU case law such a link does not need the rights holder's permission.
  Confidence: fairly high for stations established in the EU, moderate for Canadian and US ones.
- **The weak point is foreign stations.** An English court held a radio directory liable for linking to
  stations licensed only for other countries. That does not bind Portuguese courts and concerned a large
  commercial service, but it is the closest case there is.
- **The realistic event is a removal request, not a lawsuit.** Removing the station promptly matters,
  because being told about a problem changes the legal position (GS Media).
- **Where the list is stored does not change its legality.** It changes how much is affected if someone
  complains. Decided: it lives in the application's repository, in its own directory (D-016).

- **Links to station icons are acceptable too**, under the same rules as the streams: the list holds the address
  of the icon on the station's own site, never the file. Confidence: fairly high for the link, moderate for
  showing the icon next to the station and for the copy kept on the listener's computer. Four stations whose terms
  object get no icon address by default. See [Station icons](#station-icons).

That stations gain listeners and lose nothing makes a dispute less likely. It is not a legal
defence: music rights belong to labels and authors, not to the station.

## What the sources say

### Links in EU law

| Case | What it says | Meaning for us |
|---|---|---|
| [Svensson, C-466/12](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62012CJ0466) (2014) | links to works freely available on another site are not a communication to the public that needs permission; a link that gets round a restriction is. States may not widen this protection | official open streams: yes. Subscriber-only or restricted streams: no |
| [GS Media, C-160/15](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62015CJ0160) (2016) | if the content was published without consent, what matters is whether the linker knew or should have known; with a profit motive, knowledge is presumed; after a notice from the rights holder, the linker knows (§49) | stay non-commercial; act on notices |
| [Filmspeler, C-527/15](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62015CJ0527) (2017) | selling a player with built-in links to sites streaming **without** consent is a communication to the public | a player with a built-in list is not neutral; what the list contains decides |
| [VG Bild-Kunst, C-392/19](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62019CJ0392) (2021) | embedding that circumvents protection measures needs permission; consent can be limited only by **effective technological measures** (§46) | never get round a block. A sentence in terms of use is not such a measure |
| [Anne Frank Fonds, C-788/24](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62024CJ0788) (2026) | state-of-the-art geo-blocking is effective even if a VPN can defeat it | respect geo-blocks; offer no way round them |

[Directive 2019/789](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32019L0789), Art. 3: for a
broadcaster's own online service, radio programmes are treated, for copyright purposes, as communicated only
in the EU country where the broadcaster is established.
**Inference:** this makes the territorial objection weak for Portuguese and Irish stations. It does not
cover Canada, the US or the UK. How Portugal transposed it was not checked.

### TuneIn (United Kingdom)

[High Court 2019](https://caselaw.nationalarchives.gov.uk/ewhc/ch/2019/2923),
[Court of Appeal 2021](https://caselaw.nationalarchives.gov.uk/ewca/civ/2021/441). TuneIn linked to
streams and hosted no audio.

| Stations | Result |
|---|---|
| licensed in the UK, freely available | no infringement |
| licensed only in another country | infringement, because the service targeted UK users |
| unlicensed | infringement |
| recording function | TuneIn was liable for recordings its users made |

The court distinguished TuneIn from ordinary links and search engines because it aggregated, categorised
and curated stations in one place, in a service with advertising. **We share the first features, not the
advertising or the scale** (TuneIn had over a million UK website visitors a month). Whether a Portuguese
court would follow it is unknown.

### The Netherlands

A directory linking to official radio streams, Nederland.fm, lost against the collecting society Buma/Stemra
in 2012 ([case note, in Dutch](https://www.ie-forum.nl/archief/ieforum_nl/uploads/file/IE-Forum%20Noot%20van%20M_G_A_%20Egeler%20&%20A_R_%20Lodder,%20Nederland_fm%20pleegt%20auteursrechtinbreuk%20door%20te%20hyperlinken%20naar%20radiostreams%20van%20Radiostations,%20Computerrecht%202013_83.pdf)).
After Svensson, Buma/Stemra [dropped its fee for embedded streams](https://www.telecompaper.com/news/buma-stemra-schrapt-vergoeding-voor-embedded-link--999404).
A [news report](https://www.emerce.nl/nieuws/sena-haalt-bakzeil-zaak-tegen-nederlandfm) says a court later
sided with Nederland.fm against Sena because of Svensson. We saw that report only as a search summary, and
found neither the judgment nor its date.

### Portugal

From the [Code of Copyright and Related Rights](https://pgdlisboa.pt/leis/lei_print_articulado.php?nid=484&tabela=leis)
(consolidated, unofficial copy):

- Art. 187(1): broadcasters may authorise or prohibit rebroadcasting over the air, recording, making
  broadcasts available on demand, and public communication in places with paid entry. Linking to a live
  stream is not listed.
- Art. 184: producers of recordings hold the right of communication to the public. This is the right the
  EU cases interpret.
- Art. 189(1)(a): purely private, non-commercial use is outside this protection. That covers listening, not
  publishing a list.

We found no Portuguese judgment on links to radio streams.

### Copying other directories

The [Database Directive 96/9](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:31996L0009), Art. 7,
protects a database that took substantial investment against extraction of substantial parts, and against
repeated, systematic extraction of small ones.
[CV-Online, C-762/19](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62019CJ0762) ties
infringement to a risk to that investment. [Ryanair, C-30/14](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62014CJ0030)
allows contractual limits even on unprotected databases. Portugal's version is Decree-Law 122/2000, whose
text we could not obtain. So: compile by hand; Radio Browser data is declared public domain;
[onlineradiobox](onlineradiobox.md) is off limits.

### Names

A trade mark owner cannot forbid use that merely refers to its own service, if the use is honest
([Regulation 2017/1001](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32017R1001), Art. 14, for EU
marks). So a station's name used to identify that station is acceptable (confidence: fairly high).

### Station icons

A logo is protected twice: as a trade mark and usually as a copyright work. Question: may the public list hold the
address of the icon on the station's official site, so that the listener's application loads it from there (D-026)?

| Step | What the sources say | Our reading |
|---|---|---|
| The address in the list | Svensson: a link to a work freely available elsewhere needs no permission. VG Bild-Kunst was about images shown inside another page; embedding needs permission only if it gets round effective technological measures (§46) | allowed for an icon the station's page serves openly. Confidence: fairly high in the EU |
| A copy in our repository | [Renckhoff, C-161/17](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62017CJ0161) (2018): putting a freely downloadable photograph on another site is a new communication to the public and needs permission | not allowed without consent. This is why the list holds an address and not a file |
| The copy on the listener's computer | [PRCA, C-360/13](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62013CJ0360) (2014): copies on screen and in the browser cache, made while viewing a site, need no permission. Our cache lasts longer than a browser's, so this fits only partly. Portugal's Code, Art. 75(2)(a), also allows copies made by a natural person for private, non-commercial use | acceptable if the copy stays on that computer, expires and is never passed on. Confidence: moderate; private-copy rules differ between countries |
| Showing the mark | Regulation 2017/1001, Art. 14(1)(c) and (2): referring to the owner's own service is allowed if honest. [Gillette, C-228/03](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62003CJ0228): it must not suggest a commercial connection. [Audi, C-334/22](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62022CJ0334) (2024) shows that the exception is read narrowly | small, unchanged, beside the station's own name, never as our branding. Confidence: moderate, because a name alone would also identify the station |

No newer judgment on embedded images was found. [Like Company, C-250/25](https://curia.europa.eu/site/jcms/p1_1000088866/en/opinion-case-c-250-25-like-company)
had only an Advocate General's opinion in November 2026 and concerns AI answers built from press texts. UK, US and
Canadian law on images was not examined.

**Terms of the stations.** Bauer (Rádio Comercial, Cidade) does not want its content framed by other material; TSF
forbids any use of its images without permission; Corus (CHAY) reserves its logos and forbids public display. By VG
Bild-Kunst such sentences do not make the link unlawful, but they are express wishes. So the published list leaves
the icon address of these four empty. A listener can still press "Refresh from site", which makes their own
computer read the icon the station's page declares; that is private use and publishes nothing. The owner may decide
otherwise when confirming the list.

### Terms of the stations in our list

| Stations | Relevant terms | Effect |
|---|---|---|
| Rádio Comercial, Cidade ([Bauer](https://bauermedia.pt/terms)) | links and deep links to its pages are welcome, without implying partnership; content must not be framed with others' material; no scraping; service "strictly" for use in Portugal | link is fine by its terms, presentation inside another product arguably not |
| Antena 1 ([RTP](https://media.rtp.pt/rgpd/termos-e-condicoes/), 7.2) | links only to the home page unless RTP agrees in writing; RTP may demand removal | **conflicts with a direct stream link**; left out (D-020) |
| FM104 ([terms](https://broadcasting.news/terms-of-use)) | no "database or other collection of any portion" of the service, manual or automated; not to be built into another service | **conflicts with a list**; left out (D-020) |
| RFM ([terms](https://rfm.pt/termos-e-condicoes)) | beyond personal, non-commercial use, written permission | nothing specific about links |
| TSF ([terms](https://www.tsf.pt/termos-e-condicoes)) | no copying or distribution of content | nothing specific about links |
| CHAY ([Corus](https://www.corusent.com/terms-of-use/)) | content for personal, non-commercial use | nothing specific about links found |
| WNYC ([formats page](https://www.wnyc.org/audio/other-formats/)) | publishes its direct stream addresses itself | the best kind of source |
| Kiss FM, 99.7 DJX, RTÉ, Newstalk, Renascença | terms not found or not readable | unknown |

Under VG Bild-Kunst §46, terms alone do not appear to limit copyright consent. They may still bind someone
who accepted them, and they show what the station wants. Going against an express wish invites exactly the
complaint we want to avoid.

## What comparable projects do

| Project | Practice |
|---|---|
| [Radio Browser](https://api.radio-browser.info/) | about 70,000 stations, submitted by the public, data declared public domain. No removal policy found; an [open question about one](https://gitlab.com/radiobrowser/radiobrowser-api-rust/-/issues/266) has no reply |
| [Radiotray-NG](https://github.com/ebruck/radiotray-ng) | ships a file of stations inside the application's repository |
| [iprd](https://github.com/iprd-org/iprd), [m3u-radio-music-playlists](https://github.com/junguler/m3u-radio-music-playlists) | public repositories of radio M3U lists, active since 2024 and 2022 |
| [iptv-org](https://github.com/iptv-org/iptv) (television) | removal form for rights holders. In 2024 Warner Bros. sent GitHub a takedown notice; the maintainers removed its channels and [the project stayed](https://torrentfreak.com/iptv-playlist-portal-survives-dmca-takedown-from-warner-bros-240624/) |

We found no takedown of a radio list, but searched only the web, not GitHub's full notice archive. GitHub
[gives the owner about one business day](https://docs.github.com/en/site-policy/content-removal-policies/dmca-takedown-policy)
to change the content named, and disables the whole repository when all of it is said to infringe.

## Rules for us

1. Only streams the broadcaster offers to the public itself, without login, payment or an expiring key.
   Record where each address was found.
2. Prefer stations established in the EU and broadcasters that publish their stream addresses.
3. Leave out stations whose terms expressly forbid such links, unless they agree in writing. Now: Antena 1 and
   FM104. Their addresses are not recorded anywhere in the repository, documents included.
4. Never get round a block. HTTP 403 or 451 means the station is not available.
5. The application connects the listener directly to the station: no relay, no recording, no removal of
   advertisements.
6. No logo files in the repository, documents and screenshots included. The list may hold the address of an icon if
   all of this is true: the station's own page declares it for other software (`rel="icon"`, `apple-touch-icon` or
   its web manifest), it is served openly over HTTPS, and the terms do not object. It is shown small and unchanged,
   beside the name; a link to the station's site and a line saying we are not affiliated are always present. A block
   (403, 451, hot-link protection) is respected, never worked around.
7. No income of any kind: no advertising, affiliate links or paid features.
8. Compile by hand. Take nothing from directories whose terms forbid it.
9. Accept removal requests for the icon alone as well: clear the address and keep the station.
   Publish a removal contact, remove first and discuss later, and keep a "do not add again" file with names only.
10. Keep the list in `stations/` with nothing else there. The application must build and run without it, so
    removing one station or the whole directory answers a complaint. Older versions remain in the Git history;
    if a complaint covers them, the owner decides about the history.
11. Users' own lists stay on their computers. The repository never receives them, and we do not publish links to
    lists of excluded stations.
12. The owner confirms the contents before publication.
13. Ask a lawyer before any commercial use or if a formal letter arrives.

## Where the list can live

| | In the application repository | Separate public repository | Not published |
|---|---|---|---|
| Legal nature of the links | the same | the same | personal use only; lowest risk |
| If someone complains | may affect the application too | the application is untouched | nothing to complain about |
| Updating stations | mixed with code changes | independent of releases | by hand on each computer |
| Others can use it | yes | yes, also without our application | no |
| Work | least | slightly more | least |

This note recommended a separate repository, because a complaint could then not reach the application. **The
decision is the application's repository** (D-016): simpler to maintain, with the same legal nature. The price is
that an unanswered complaint can block the application together with the list. Rules 9 and 10 reduce that: GitHub
first asks for the named content to be changed, and removing it promptly normally settles the matter (inference
from GitHub's policy and the iptv-org case).
