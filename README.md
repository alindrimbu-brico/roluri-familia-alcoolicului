# Roluri în familia alcoolicului

Un site static, într-un singur fișier, despre ce se întâmplă cu oamenii din jurul unei persoane
dependente de alcool — și despre ce se poate schimba, începând cu ei.

**Live:** https://alindrimbu-brico.github.io/roluri-familia-alcoolicului/

---

## Ce conține

| Secțiune | Despre ce e |
|---|---|
| **Sistemul familial** | Familia ca mobil suspendat: diagramă interactivă a celor șase poziții și a echilibrului dintre ele |
| **Regulile nescrise** | „Nu vorbi. Nu simți. Nu avea încredere." (Claudia Black) |
| **Cele șase roluri** | Persoana dependentă, facilitatorul, eroul, țapul ispășitor, copilul pierdut, mascota — fiecare cu ce se vede, ce e dedesubt, la ce folosește familiei, cât costă, ce ajută |
| **Triunghiul dramatic** | Salvator · Persecutor · Victimă și rotația dintre ele (Stephen Karpman) |
| **Copiii deveniți adulți** | Tiparele descrise de Janet Woititz, cu ambele fețe |
| **Drumul spre vindecare** | Cele trei „nu"-uri, detașarea cu iubire, limitele, criza de după oprire |
| **Modelul Minnesota** | Istoric, convingeri fondatoare, cele șase faze de tratament, o zi în program, cei doisprezece pași într-un explorator interactiv, săptămâna familiei, dovezile Cochrane 2020, limitele modelului, listă de verificare pentru alegerea unui centru |
| **Recunoaștere** | Un chestionar de auto-reflecție, explicit nediagnostic |
| **Resurse** | Al-Anon, Alateen, Alcoolicii Anonimi, psihoterapie, linii de urgență din România |

## Cum e construit

Un singur fișier `index.html`, fără build, fără dependențe de rulare, fără framework.

- HTML, CSS și JavaScript scrise de mână, într-un singur document
- Tipografie: familia [Alegreya](https://fonts.google.com/specimen/Alegreya) (Alegreya, Alegreya Sans, Alegreya Sans SC), încărcată din Google Fonts, cu suport complet pentru diacriticele românești
- Diagramele sunt SVG generat în pagină — fără imagini externe, fără biblioteci de grafică
- Temă deschisă și închisă, ambele proiectate explicit (`prefers-color-scheme`)
- Responsiv, cu navigare la tastatură și stări de focus vizibile
- Respectă `prefers-reduced-motion`
- Fără cookie-uri, fără analytics, fără urmărire

## Rulare locală

Fișierul se deschide direct în browser:

```bash
git clone https://github.com/alindrimbu-brico/roluri-familia-alcoolicului.git
cd roluri-familia-alcoolicului
# deschide index.html în browser
```

Sau, pentru un server local:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Publicare

Publicat prin **GitHub Pages** din ramura `main`, directorul rădăcină
(*Settings → Pages → Source: Deploy from a branch → main / (root)*).

## Surse și fundamentare

Conținutul sintetizează modele clinice consacrate:

- **Sharon Wegscheider-Cruse** — rolurile din familia alcoolică (*Another Chance: Hope and Health for the Alcoholic Family*, 1981)
- **Claudia Black** — regulile nescrise ale familiei (*It Will Never Happen to Me*, 1981)
- **Stephen Karpman** — triunghiul dramatic (*Fairy Tales and Script Drama Analysis*, 1968)
- **Murray Bowen** — teoria sistemelor familiale
- **Janet G. Woititz** — *Adult Children of Alcoholics* (1983)
- **Nelson Bradley** și **Daniel Anderson** — modelul Minnesota (Willmar State Hospital & Hazelden, din 1949)
- **Kelly, J. F., Humphreys, K., & Ferri, M.** (2020) — *Alcoholics Anonymous and other 12-step programs for alcohol use disorder*, Cochrane Database of Systematic Reviews.
  [DOI: 10.1002/14651858.CD012880.pub2](https://doi.org/10.1002/14651858.CD012880.pub2)

Datele de contact ale organizațiilor din România au fost verificate în august 2026, din surse publice:
[Al-Anon România](https://apartinatori.anonimi.org.ro/), [Alcoolicii Anonimi România](https://alcooliciianonimi.ro/),
[ANES](https://anes.gov.ro/asistenta-pentru-victime/call-center/).

## Precizare importantă

Materialul are scop informativ și educativ. Nu este un instrument de diagnostic, nu înlocuiește
consultul psihologic sau psihiatric și nu formulează predicții despre un caz anume.

**În caz de violență sau de sevraj cu convulsii, sunați la 112.**
Linia națională pentru victimele violenței domestice: **0800 500 333**.

## Licență

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ro) — poți partaja și
adapta materialul necomercial, cu atribuire, redistribuind în aceleași condiții. Vezi [LICENSE](LICENSE).

Pagina nu este afiliată cu Alcoholics Anonymous, Al-Anon sau Alateen și nu este aprobată de acestea.

## Contribuții

Corecturi factuale, îmbunătățiri de acuratețe clinică și de accesibilitate sunt binevenite —
deschideți un *issue* sau un *pull request*.
