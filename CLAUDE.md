# Planung – pokyny pro Claude

Projekt: Google Apps Script (Sheets, Gmail, Drive, Forms, Calendar), nasazovaný přes `clasp`. Komunikuj česky.

## Konvence kódu
- Hlavička každého souboru: Autor: Petr Fait, datum poslední změny, verze. Hned pod ní „Menu kódu“ se seznamem funkcí v pořadí, v jakém jsou v souboru.
- Každá funkce má hlavičkový komentář česky (co dělá, vstupy, výstupy).
- ES6+, `try/catch` s logováním, dávkové čtení a zápis (`getValues`/`setValues`), `LockService` u zápisů čítačů a ID.
- Před změnou, která může ovlivnit jiný proces, nejdřív upozorni a nabídni alternativy.

## Subagenti (`.claude/agents/`)
| Agent | Kdy ho použít |
|---|---|
| `gas-reviewer` | Po každé větší změně `.gs` a před nasazením. Hlídá chyby, souběh, limity a bezpečnost. Jen čte. |
| `gas-ui-reviewer` | Po změně HTML/JS/CSS ve webové aplikaci. Hlídá `google.script.run`, XSS a UX. Jen čte. |
| `gas-tester` | Po změně logiky (ID, termíny, stavy, výpočty) nebo k ověření opravy. Testy v Node.js s mocky GAS služeb (`node --test tests/`) a `testData_…()` pro editor. Produkční kód nemění. |
| `gas-header-keeper` | Na konci úprav `.gs`: datum, verze, Menu kódu a JSDoc. Mění jen komentáře. |
| `clasp-deployer` | Jen na výslovný pokyn k push nebo nasazení. Funguje tam, kde je clasp přihlášený. |

Doporučené pořadí po úpravě: implementace → `gas-reviewer` (+ `gas-ui-reviewer`, pokud se měnilo HTML) + `gas-tester` → oprava nálezů → `gas-header-keeper` → commit → případně `clasp-deployer`.
Oba reviewery a tester lze spustit paralelně.
