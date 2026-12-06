# Podklady: modelová prihlasovacia stránka

Toto je krátka špecifikácia na navrhnutie testov. Nejde o reálnu aplikáciu ani o skutočné prihlasovacie údaje. Nič nemusíš inštalovať ani programovať.

## Správanie stránky

1. Formulár má polia **E-mail** a **Heslo** a tlačidlo **Prihlásiť sa**.
2. Pri správnom e-maile a hesle sa používateľka dostane na stránku **Môj účet** a zobrazí sa tlačidlo **Odhlásiť sa**.
3. Pri existujúcom e-maile a nesprávnom hesle zostane na prihlasovacej stránke a zobrazí sa správa **Nesprávny e-mail alebo heslo.**
4. Keď nechá obe polia prázdne a stlačí Prihlásiť sa, pri e-maile sa zobrazí **Vyplň e-mail.** a pri hesle **Vyplň heslo.** Prihlásenie neprebehne.
5. Po kliknutí na Odhlásiť sa sa vráti na prihlasovaciu stránku a už nie je prihlásená.

## Modelové testovacie dáta

- Existujúci účet: `testerka@example.test`
- Správne modelové heslo: `GitTrening2026!`
- Nesprávne modelové heslo: `NespravneHeslo!`

Pre prvé tri testy začni v neprihlásenom stave. Pri dobrovoľnom teste odhlásenia začni ako prihlásená používateľka.
