<div align="center">

# Clegendary Launcher

**Ukraiński program uruchamiający Minecraft: Java Edition**

[![Najnowsze wydanie](https://img.shields.io/github/v/release/WER-CORE/CL-Win-Edition--Update?label=Wydanie&style=flat-square)](https://github.com/WER-CORE/CL-Win-Edition--Update/releases/latest)
[![Pobrania](https://img.shields.io/github/downloads/WER-CORE/CL-Win-Edition--Update/total?label=Pobrania&style=flat-square)](https://github.com/WER-CORE/CL-Win-Edition--Update/releases)
[![Ukraiński projekt](https://img.shields.io/badge/Powsta%C5%82o_w-Ukrainie-0057b7?style=flat-square)](https://github.com/WER-CORE/CL-OpenSource)

[**Oficjalna strona**](https://cl-launcher.app/) · [**Dokumentacja**](https://wiki.cl-launcher.app/) · [**Pobierz**](https://github.com/WER-CORE/CL-Win-Edition--Update/releases/latest) · [Kod źródłowy](https://github.com/WER-CORE/CL-OpenSource) · [Zgłoś problem](https://github.com/WER-CORE/CL-OpenSource/issues) · [Discord](https://discord.gg/RhyZjACs2U)

**Języki README:** [Українська](README.md) · [English](README_Translate/README_en_US.md)  
Tłumaczenia na inne języki: [dołącz do projektu w Crowdin](https://uk.crowdin.com/project/clegendary-launcher)

</div>

---

> [!NOTE]
> To repozytorium zawiera **wydania i aktualizacje** programu CLegendary Launcher. Kod źródłowy i materiały dla deweloperów znajdziesz w repozytorium [CL-OpenSource](https://github.com/WER-CORE/CL-OpenSource).

## O programie

**CLegendary Launcher (CL)** to ukraiński program uruchamiający Minecraft: Java Edition o otwartym kodzie źródłowym. Pozwala uruchamiać grę i zarządzać jej wersjami oraz modami w jednym interfejsie.

Rozwijamy ukraińskie oprogramowanie i staramy się, aby było wygodne w codziennym użyciu.

## Funkcje

- **Wersje Minecrafta.** Instalowanie i uruchamianie obsługiwanych wersji gry.
- **Historyczne wersje.** Pre-Classic, Classic, Indev, Infdev, Alpha i Beta dzięki integracji z [BetaCraft](https://betacraft.uk/). Zgodność poszczególnych wersji zależy od systemu operacyjnego i środowiska Java.
- **Mody i dodatki.** Wyszukiwanie i instalowanie dodatków z serwisów [Modrinth](https://modrinth.com/) i [CurseForge](https://www.curseforge.com/minecraft).
- **Loadery modów.** Obsługa kilku ekosystemów, w tym Forge, Fabric, Quilt i NeoForge. Dostępność poszczególnych loaderów zależy od wersji gry.
- **Logowanie.** Obsługa różnych sposobów logowania, w tym za pomocą konta Microsoft i LittleSkin.
- **Ustawienia.** Opcje uruchamiania i wyglądu oraz zarządzanie zainstalowanymi wersjami.

## Interfejs

<div align="center">
<img width="750" alt="Інтерфейс Clegendary Launcher — скриншот 1" src="https://github.com/user-attachments/assets/4f4696dd-031d-4d5f-b564-2b5225a62ace" />
<img width="750" alt="Інтерфейс Clegendary Launcher — скриншот 2" src="https://github.com/user-attachments/assets/6d77eea0-c810-4a59-a42f-980b633d2ff1" />
</div>

## Pobieranie i instalacja

1. Otwórz [oficjalną stronę](https://cl-launcher.app/) lub stronę [najnowszego wydania](https://github.com/WER-CORE/CL-Win-Edition--Update/releases/latest).
2. Zapoznaj się z opisem wydania i listą dostępnych plików.
3. Pobierz pakiet dla swojego systemu operacyjnego. Wszystkie oficjalne pakiety zawierają środowisko .NET Runtime, więc nie trzeba go instalować osobno.
4. Zainstaluj lub rozpakuj program zgodnie z instrukcjami dołączonymi do wydania.

### Linux (repozytorium Flatpak)

Zalecany sposób instalacji w systemie Linux (`x64`) to skorzystanie z repozytorium Flatpak projektu CL podpisanego kluczem GPG:

```bash
flatpak install --user -y https://wer-core.github.io/CL-OpenSource/cl.flatpakref
```

Aktualizacje z dodanego repozytorium można zainstalować poleceniem `flatpak update io.github.wer_core.cl-opensource`. Automatyczne aktualizowanie zależy od ustawień systemu i centrum oprogramowania.

Ze strony wydań możesz też pobrać obraz **AppImage** (`x64` / `arm64`) lub pakiet offline **`CLegendaryLauncher-x64.flatpak`** do ręcznej instalacji.

> [!IMPORTANT]
> **Bezpieczne pobieranie**
>
> Pobieraj Clegendary Launcher wyłącznie z oficjalnych źródeł:
>
> - [Oficjalna strona Clegendary Launcher](https://cl-launcher.app/)
> - [GitHub Releases](https://github.com/WER-CORE/CL-Win-Edition--Update/releases/latest)
>
> Program nie ma obecnie podpisu cyfrowego, dlatego Windows SmartScreen może wyświetlić ostrzeżenie o nieznanym wydawcy.
>
> Przed uruchomieniem upewnij się, że plik pochodzi z jednego z oficjalnych źródeł. Jeśli masz wątpliwości co do jego pochodzenia, nie uruchamiaj pliku.

## Zgodność

| Wersja          | Windows | Linux | macOS | Status                                       |
| --------------- | :-----: | :---: | :---: | -------------------------------------------- |
| **CL Avalonia** |    ✓    |   ✓   |   ✓   | Aktualna wersja wieloplatformowa             |
| **CL WPF**      |    ✓    |   —   |   —   | Starsza wersja wyłącznie dla systemu Windows |

Dostępność poszczególnych funkcji może się różnić w zależności od platformy. Obsługa danego systemu operacyjnego nie gwarantuje zgodności ze wszystkimi wersjami Minecrafta.

## Pomoc i opinie

Masz propozycję lub udało Ci się znaleźć błąd? [Utwórz zgłoszenie w publicznym repozytorium](https://github.com/WER-CORE/CL-OpenSource/issues) lub skontaktuj się ze [społecznością na Discordzie](https://discord.gg/RhyZjACs2U). W zgłoszeniu błędu podaj wersję CL, system operacyjny i kroki potrzebne do odtworzenia problemu.
Chcesz pomóc w tłumaczeniu? Przejdź na stronę projektu w serwisie [Crowdin](https://uk.crowdin.com/project/clegendary-launcher).

## Podziękowania i licencje

Dziękujemy autorom bibliotek, usług i narzędzi, na których opiera się Clegendary Launcher. Szczególnie dziękujemy zespołom **Modrinth** i **CurseForge**, twórcom obsługiwanych loaderów modów oraz autorom użytych elementów interfejsu i ikon.

Szczególne podziękowania dla **[BetaCraft](https://betacraft.uk/)** ([GitHub](https://github.com/betacraftuk)) za zachowanie historycznych wersji Minecrafta, archiwum metadanych i narzędzia zapewniające zgodność. Integracja z BetaCraft umożliwiła obsługę historycznych wersji w CL. Clegendary Launcher jest niezależnym projektem bez formalnych powiązań z BetaCraft.

Informacje o komponentach innych firm i ich licencjach znajdziesz w [kodzie źródłowym](https://github.com/WER-CORE/CL-OpenSource) i plikach towarzyszących projektu.

## Informacje prawne

Clegendary Launcher nie jest oficjalnym produktem Mojang Studios ani Microsoftu i nie jest z nimi powiązany. Minecraft i powiązane znaki towarowe należą do ich właścicieli.

---

<div align="center">

**Wspierajmy to, co nasze. 🇺🇦**

Jeśli CL Ci się przydał, wesprzyj projekt gwiazdką na [GitHubie](https://github.com/WER-CORE/CL-OpenSource).

</div>
