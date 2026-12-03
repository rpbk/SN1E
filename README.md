# ŚN1E

Symulator cząstek i drzewociągów. Działa w przeglądarce, obliczenia wykonuje na GPU.

Można zmieniać reguły ruchu, formę i zachowanie cząstek. Program ma też:

- Własny język skryptowy z konsolą, komendami po polsku i angielsku oraz dostępem do parametrów symulacji.
- Oscylator bitowy RAC oparty na maszynie B-W. Jej taśmy generują sygnały, którymi można sterować parametrami.
- Więzi między parametrami i źródłami sterowania: audio, mikrofonem, oscylatorem i kontrolerem.
- Pola OPMAP oraz POLSKIHEX do zapisu i wymiany ustawień gazów.
- Zapis scen i nagrywanie obrazu z dźwiękiem do MP4 lub WebM.

![ŚN1E](docs/screenshot.png)

## Techstack

HTML, CSS, JavaScript, WebGPU i shadery WGSL. Własny interfejs immediate-mode (IMGUI / LabUI) na Canvas 2D. Web Audio API do dźwięku, MediaRecorder do nagrywania.

Cała aplikacja mieści się w pliku [SN1E.html](SN1E.html). Bez frameworka i bez budowania projektu.

## Jak uruchomić

[Otwórz aplikację](https://apps.tempolux.life/assets/applications/application-58d01b9e96d1fe5d.html) w Chrome lub Edge z obsługą WebGPU i włączoną akceleracją sprzętową.

Lokalnie: pobierz repozytorium i uruchom serwer w jego katalogu. Jeśli masz Pythona:

```sh
python -m http.server 8000
```

Otwórz [localhost:8000/SN1E.html](http://localhost:8000/SN1E.html). Wybierz przykład z galerii albo zmieniaj parametry bieżącej symulacji. Przycisk **Nagrywaj** rozpoczyna nagranie, **STOP** zapisuje film.

Wersja 1.2.1 (iter323) zawiera poprawki nagrywania obrazu i audio.

Rafał Borkowski / [Tempolux](https://www.tempolux.life). Licencja [MIT](LICENSE).

[Historia repozytorium](docs/history.md)
