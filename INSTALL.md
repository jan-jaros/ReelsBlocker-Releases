# Instalace ReelsBlockeru

1. V telefonu stáhněte [ReelsBlocker.apk](https://github.com/jan-jaros/ReelsBlocker-Releases/releases/latest/download/ReelsBlocker.apk).
2. Otevřete soubor a jednorázově povolte instalaci z použité aplikace (prohlížeč, správce souborů). Po instalaci povolení vypněte.
3. Otevřete ReelsBlocker a klepněte na **Otevřít nastavení přístupnosti**.
4. Vyberte **Stažené aplikace → ReelsBlocker** a službu zapněte.
5. Je-li volba šedá: **Nastavení → Aplikace → ReelsBlocker → ⋮ → Povolit omezená nastavení**, potom krok 4 zopakujte.
6. Xiaomi: zapněte **Automatické spouštění** a v úspoře baterie zvolte **Bez omezení**.

Hlavní obrazovka má potom ukazovat „Ochrana je aktivní“.

## Ověření souboru

Ve Windows: `Get-FileHash ReelsBlocker.apk`. Výsledek musí odpovídat souboru `SHA256SUMS.txt` u dané verze:

`50e08e445879fdf9904dfad2e8a87adc82e52b5a9ff738ad4b2c84c3cec87573`

## Aktualizace

Stáhněte nové APK ze stejného odkazu a nainstalujte ho přes starou verzi. Nastavení, statistiky i aktivní zámek zůstanou. Pokud telefon hlásí konflikt podpisu, soubor nepochází od stejného autora a neinstalujte ho.

## Ověřování vývojářů Googlem

Google od 30. 9. 2026 zavádí ověřování vývojářů ve čtyřech zemích a v roce 2027 ho plánuje rozšířit. Instalace neověřené aplikace pak může vyžadovat „advanced flow“ v nastavení telefonu s jednorázovým jednodenním čekáním. Aktuální pravidla: <https://developer.android.com/developer-verification>.

## Odinstalace

Vypněte službu v nastavení přístupnosti a aplikaci běžně odinstalujte. Jde to i během Strict Mode.
