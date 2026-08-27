# Oryn — pravne stranice

Privacy Policy i Terms of Use za aplikaciju **Oryn: Life RPG**, kao samostalne
HTML stranice bez ijedne spoljne zavisnosti (nema fontova, skripti ni slika sa
mreže). Dvojezično EN/SR, sa prekidačem; bez JavaScripta se prikazuju oba jezika,
jer pravni tekst ne sme da zavisi od skripte.

| fajl | URL posle deploy-a |
|---|---|
| `index.html` | `https://pdzunic.github.io/oryn-legal/` |
| `privacy.html` | `https://pdzunic.github.io/oryn-legal/privacy.html` |
| `terms.html` | `https://pdzunic.github.io/oryn-legal/terms.html` |

## Prvo puštanje

Ovaj folder živi u privatnom repou aplikacije, a objavljuje se iz **zasebnog
javnog repoa** — da kod ostane privatan, a stranice besplatno javne.

```bash
cd /Volumes/KINGSTON/XcodeProjects/LifeQuest/legal
git init
git add index.html privacy.html terms.html README.md
git commit -m "Privacy Policy i Terms of Use"
git branch -M main
gh repo create pdzunic/oryn-legal --public --source=. --push
```

Zatim uključi GitHub Pages:

```bash
gh api -X POST repos/pdzunic/oryn-legal/pages -f 'source[branch]=main' -f 'source[path]=/'
```

ili ručno: **Settings → Pages → Source: `main` / `root` → Save**.
Prvi build traje minut-dva.

## Izmene kasnije

```bash
cd /Volumes/KINGSTON/XcodeProjects/LifeQuest/legal
git add -A && git commit -m "opis izmene" && git push
```

Pri svakoj izmeni sadržaja **promeni i datum** („Last updated" / „Poslednja
izmena") na obe stranice — politika koja se menja bez novog datuma je crvena
zastavica i za korisnike i za regulatora.

## Gde ovi linkovi idu

- **App Store Connect → App Privacy → Privacy Policy URL** → `privacy.html`
- **App Store Connect → App Information → License Agreement** → `terms.html`
  (ili ostavi Apple-ov standardni EULA i koristi ovaj kao dopunu)
- **Paywall u aplikaciji** — Apple traži da linkovi ka uslovima i politici budu
  vidljivi na ekranu sa pretplatom, ne samo na sajtu

## Šta je u tekstu provereno, a ne pretpostavljeno

- `ai_usage_log` čuva samo tip poziva, broj tokena, model i vreme — **nijedan
  sadržaj poruka**; polisa to izričito tvrdi
- Supabase projekat je u `eu-central-1` (Frankfurt) → podaci o nalogu ostaju u EU
- Rang lista sezone javno prikazuje nadimak, avatar i sezonski XP → posebno
  istaknuto, jer je to jedini podatak vidljiv drugim korisnicima
- Zavisnosti iz projekta: supabase-swift, GoogleSignIn-iOS, purchases-ios
  (RevenueCat) → spisak obrađivača se poklapa sa onim što je stvarno u buildu
