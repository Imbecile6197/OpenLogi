# OpenLogi – české překlady

Fork projektu [AprilNEA/OpenLogi](https://github.com/AprilNEA/OpenLogi), který slouží k posílání českých překladů do oficiální verze. Změny se odsud posílají jako pull requesty do AprilNEA/OpenLogi; samotnou aplikaci instalujte vždy z oficiálního projektu.

## Příspěvky do oficiální verze

- Česká lokalizace celého rozhraní ([#1669](https://github.com/AprilNEA/OpenLogi/pull/1669)), průběžně doplňovaná v [#1728](https://github.com/AprilNEA/OpenLogi/pull/1728), [#1850](https://github.com/AprilNEA/OpenLogi/pull/1850), [#2034](https://github.com/AprilNEA/OpenLogi/pull/2034) a [#2557](https://github.com/AprilNEA/OpenLogi/pull/2557).
- Oprava přetékajícího přepínače „Spravovat toto zařízení“ u delších překladů ([#1670](https://github.com/AprilNEA/OpenLogi/pull/1670)).

## Instalace na Fedoru

Stáhněte balíček `.rpm` pro `linux-amd64` z [vydání OpenLogi](https://github.com/AprilNEA/OpenLogi/releases/latest) a nainstalujte ho:

```sh
sudo dnf install ./openlogi-v*-linux-amd64.rpm
systemctl --user enable --now openlogi-agent.service
```

Jazyk se nastaví automaticky podle systému, případně ručně v **Nastavení → Vzhled → Jazyk → Čeština**. Párování spustíte tlačítkem **Přidat zařízení** na obrazovce Zařízení.

Starší české balíčky z doby, kdy se aplikace stavěla z tohoto forku, zůstávají ke stažení v [Releases](https://github.com/Imbecile6197/OpenLogi/releases).
