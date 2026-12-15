[English](README.en.md) · **Polski**

# EP-2350 Ting · Config Studio

**[Otwórz edytor online](https://maciejjankowski.com/fun-and-games/instruments/ting/)**

Przeglądarkowy edytor `config.json` dla EP-2350 Ting. Ułóż łańcuch efektów, przypisz modulacje i obserwuj zmiany w podglądzie JSON. Jeden bank mieści cztery presety.

![Edytor z otwartym presetem Tape Trail, gałkami efektu Delay i podglądem JSON](docs/editor.png)

## Pierwszy bank w minutę

1. Pobierz [ZIP projektu](https://github.com/maciejjankowski/te-ep-ting-2350/archive/refs/heads/main.zip), rozpakuj i otwórz `index.html` w przeglądarce. Nie trzeba instalować aplikacji. Do załadowania Reacta i Babela z CDN potrzebny jest internet.
2. Przycisk **English** zmienia język bez utraty ustawień. Wybierz **Night Shift**, **Dub & TV Gangster** lub **Factory ROM**. Możesz też otworzyć własny plik przez **Wczytaj JSON**.
3. Wybierz slot i przeciągnij gałkę w górę lub w dół. Przytrzymaj **Shift** do precyzyjnej regulacji. Działają też strzałki. Dwuklik przywraca domyślną wartość parametru efektu.
4. Sprawdź komunikaty walidacji i kliknij **Pobierz config.json**. Zapisz zmiany przed przełączeniem banku, bo nowy bank zastępuje cały zestaw.

Kliknij przycisk efektu nad łańcuchem DSP, żeby dodać blok na końcu. Przeciągnij uchwyt z sześcioma kropkami, żeby zmienić kolejność, lub wybierz go klawiszem Tab i użyj strzałek ↑ ↓. Modulacje przesuwają się razem z blokiem.

## Oficjalne materiały Teenage Engineering

- [Strona produktu EP-2350 Ting](https://teenage.engineering/store/ep-2350-ting)
- [Paczki presetów i sampli oraz instrukcja instalacji](https://teenage.engineering/downloads/ep-2350/sound-packs)
- Presety FX (ZIP) · [Radio](https://teenage.engineering/_img/6932f5aee678a840cb2a2510_original.zip) · [Mysterious](https://teenage.engineering/_img/6932f5dbb498744324998672_original.zip) · [Dub](https://teenage.engineering/_img/6932f608854b3640cbcd556c_original.zip)

## Night Shift

[Bank czterech presetów w JSON](presets/night-shift.json) korzysta z fabrycznych sampli. Na początek wybierz **Tape Trail** i porusz uchwytem, żeby zmienić liczbę powtórek echa.

| Slot | Preset | Charakter brzmienia | Uchwyt |
| --- | --- | --- | --- |
| 1 | Tape Trail | Przyciemnione echo z przesłuchem między kanałami | Sprzężenie zwrotne |
| 2 | Sub Room | Oktawa w dół z domieszką oryginału i krótkim pogłosem | Czas pogłosu |
| 3 | AM Radio | Wąskie pasmo i przester w stylu radia tranzystorowego | Udział przesteru |
| 4 | Tin Moon | Metaliczne przesunięcie częstotliwości z długim pogłosem sprężynowym | Przesunięcie częstotliwości |

## Przed wgraniem

Edytor sprawdza m.in. powtórzone bloki efektów, numery wierszy modulacji i sumę zadeklarowanych rozmiarów sampli. Pliki WAV trzeba skopiować osobno. Zachowaj kopię oryginalnego `config.json`.

To nieoficjalny edytor bez odsłuchu DSP. Presety Night Shift nie były testowane na urządzeniu.
