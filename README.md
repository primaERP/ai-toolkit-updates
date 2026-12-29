# ai-toolkit-updates

Oznámení aktuální verze **ABRA AI Toolkitu**, interního nástroje ABRA Software pro bezpečný vývoj
aplikací s pomocí AI.

## K čemu repo slouží

Toolkit si po spuštění přečte soubor [`version.json`](version.json) a porovná ho se svou verzí. Je-li
tady uvedená novější, ukáže v panelu Aktualizace, že je k dispozici nová verze, a odkáže na interní
stránku ke stažení.

Repo je veřejné jen proto, aby kontrola fungovala bez přihlášení a bez přístupu do soukromých
repozitářů. **Není tu žádný kód ani balíček Toolkitu** — ty jsou dostupné jen uvnitř ABRA.

## Soubor `version.json`

| Položka | Význam |
|---|---|
| `format` | Verze formátu souboru (zatím `1`). |
| `toolkit` | Verze Toolkitu, která je nasazená a ke stažení. |
| `storybook` | Verze knihovny komponent přibalené k této verzi Toolkitu. |
| `publishedAt` | Datum oznámení (RRRR-MM-DD). |

Toolkit podle souboru nic nestahuje ani nespouští, jen zobrazí upozornění na novou verzi.

## Jak se soubor mění

Zapisuje se až po nasazení nové verze na interní stránku ke stažení, a to příkazem
`node tools/publish_release.mjs announce --push` z interního repozitáře. Ručně ho prosím neupravujte —
oznámená verze, která ke stažení ještě není, by uživatele zmátla.

## English

This repository publishes the current version number of ABRA AI Toolkit, an internal ABRA Software
tool. The Toolkit reads `version.json` to tell its users that a newer version is available. No source
code or packages are published here.
