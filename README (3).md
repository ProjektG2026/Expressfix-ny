# ExpressFix

Förmedlar ett konstaterat fel till rätt mekaniker. Undersökning först, offert sen, och kunden bestämmer. ExpressFix är kanalen — inte parten. Arbetet, garantin och ansvaret står verkstaden för.

## Filerna

Sajten är statisk och ligger på GitHub Pages. Ingen build behövs.

| Fil | Vad den är |
|---|---|
| `index.html` | Startsidan. Knapparna går till inloggningarna. |
| `app.html` | Kundvyn — logga in, beskriv problemet, följ ärendet. |
| `verkstad.html` | Verkstadsvyn — ta ärende, fylla i fynd, lämna offert. |
| `betyg.html` | Betygssidan — kundens omdöme om verkstaden och om oss. |
| `CNAME` | Kopplar domänen `expressfix.se`. |

## Publicera

1. Repot: `github.com/ProjektG2026/expressfix`
2. Settings → Pages → Build and deployment → Source: `Deploy from a branch`, branch `main`, mapp `/ (root)`
3. Sidan ligger på `https://projektg2026.github.io/expressfix/`

## Egen domän

DNS ligger hos Cloudflare. Posterna där:

```
TXT    _github-pages-challenge-ProjektG2026   <värdet GitHub visar>
A      @    185.199.108.153
A      @    185.199.109.153
A      @    185.199.110.153
A      @    185.199.111.153
CNAME  www  projektg2026.github.io
```

Alla poster ska stå på **DNS only** — grå moln, inte orange. Cloudflare proxar annars trafiken och då kan GitHub inte utfärda sitt HTTPS-certifikat. Efter verifieringen: Settings → Pages → Custom domain = `expressfix.se`, och kryssa i `Enforce HTTPS`.

## Appen mot Supabase

Alla fyra HTML-filerna innehåller den publika nyckeln. Den är gjord för att ligga öppet i webbläsaren — det som skyddar datan är RLS-reglerna, inte nyckelns hemlighet.

## Flödet

Kunden beskriver problemet med egna ord. Närmaste lediga mekaniker tar in bilen till en **undersökning** till ordinarie pris och konstaterar felet. Kunden betalar undersökningen oavsett vad han sedan väljer.

Sedan lämnar verkstaden sin **offert** — vad jobbet går ut på, vad han tar för det, och när han kan göra det. Har han delen hemma från en äldre bil kan han gå lägre, och skriver då varför. Kunden ser även **marknadsläget** för felet, med källa och datum: ett ungefärligt läge att förhålla sig till, inte ett pris på hans jobb.

Kunden säger ja eller nej. Tackar han nej behåller han diagnosen och kan lägga ut ärendet igen — den förra offerten följer med, och nästa verkstad kan svara lägre.

Blir jobbet större under arbetet får verkstaden **begära ändring**, och kunden godkänner innan arbetet fortsätter.

Efter avslutat ärende sätter kunden två betyg: ett på verkstaden, som visas öppet och hjälper nästa bilägare, och ett på oss — begriplighet, snabbhet, trygghet och helheten. Det sista visas bara internt. Mottot är *vi kan alltid bli bättre*.

## Databasen

Nitton tabeller. De viktigaste:

`case_` ärendet med sin status · `inspection` undersökningen och fyndet · `offer` verkstadens offert, med `uses_own_part` för del-på-hyllan · `change_request` ändringen som kunden godkänner · `workshop_rating` och `expressfix_rating` betygen · `price_reference` marknadsläget med källa · `job_outcome` och vyn `var_statistik` — de verkliga priserna från avslutade jobb.

Statusen sätts aldrig direkt. Den ändras bara genom funktionen `transition_case`, som vägrar otillåtna hopp och loggar varje steg i `case_event`.

## SQL-filerna

Körs i ordning i Supabase → SQL Editor.

```
schema-v1.sql              tabellerna
seed-1-lander.sql          länder
seed-2-kategorier.sql      kategoriträdet
seed-3-texter.sql          texterna
rls-v1.sql                 behörighetsreglerna
prisreferens.sql           marknadsläget
prisreferens-koppling.sql  fyndet kopplas till en referensrad
egna-priser.sql            insamlingen av verkliga priser
betyg.sql                  betygstabellerna och deras texter
betyg-funktion.sql         funktionerna som sparar betygen
```

Alla är idempotenta — de går att köra om.

`RATTELSER/` innehåller de filer som rättade fel under bygget. De behövs inte längre, men de förklarar varför reglerna ser ut som de gör.

## Två konton i test

`projekt.g2026@gmail.com` är kund, `alijagezim0@gmail.com` är verkstad. Logga in i app.html med kundkontot och i verkstad.html med verkstadskontot, i två flikar.

## Att göra

- [x] Kontaktuppgifter på plats: `projekt.g2026@outlook.com` och 076-779 30 84
- [ ] Skriv villkoren, med ansvarsfriskrivningen tidigt och i klartext
- [ ] Integritetspolicy — namn, telefon och fordonsuppgifter är personuppgifter
- [ ] PRV-kontroll av namnet
- [ ] Ring tio verkstäder i Halmstad
