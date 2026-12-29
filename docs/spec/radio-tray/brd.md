# Radio Tray — BRD

> Owner's request of 2026-12-29, translated from Ukrainian. The translation adds nothing;
> interpretation belongs in `spec.md`, unresolved points in `questions.md`.

## Request (translated)

I want to create a small application for different operating systems that plays online radio and
makes it convenient to control.

My research is here: `docs/research/`
([radio-tray-spec.md](../../research/radio-tray-spec.md),
[radio-tray.presets.json](../../research/radio-tray.presets.json)).

In general this resource looks interesting to me; can we take the streams we need from it?
<https://onlineradiobox.com/>

Also, I am currently listening to this station and it periodically stops; after reloading the page,
or simply play/pause, the stream resumes. This is probably the main reason I want such a service: it
should play radio reliably, or as a last resort switch over.
<https://onlineradiobox.com/ca/chay/?cs=ca.chay>

Overall, I need all of these radios for learning languages, that is, to immerse myself in the
environment. I am now learning English and Portuguese (the European variant), so it is also important
to be able to switch the radio to that environment. We therefore must collect the information needed
for radio stations to be sorted by broadcast language. It would also be useful to have some filters,
to choose the country and styles. If you find this knowledge in the named service, or in other
services that you find, that would be great too.

I currently use mostly Linux (Ubuntu) and macOS. So it is worth building for them first, and first of
all for Linux. Windows comes at the very end.
