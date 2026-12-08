# Przetwarzanie Sygnałów w Pythonie (Signal Processing)

Repozytorium zawiera materiały dydaktyczne i praktyczne przykłady z zakresu przetwarzania sygnałów w języku **Python**. Projekt został podzielony na wersję z pełnymi rozwiązaniami (dla prowadzącego) oraz wersję roboczą (dla ucznia).

---

## Zakres tematyczny

Notatniki przeprowadzają krok po kroku przez najważniejsze zagadnienia analizy i filtracji sygnałów dyskretnych:

1. **Analiza widmowa i Transformacja Fouriera (FFT):**
   * Generowanie zaszumionego sygnału złożonego ze składowych sinusoidalnych.
   * Dobór parametrów próbkowania zgodnie z twierdzeniem Nyquista-Shannona ($f_s \ge 2B$).
   * Przejście z dziedziny czasu do dziedziny częstotliwości (`scipy.fftpack.fft`) i wizualizacja widma amplitudowego.
2. **Filtracja w dziedzinie częstotliwości:**
   * Projektowanie prostego filtra dolnoprzepustowego poprzez maskowanie widma.
   * Rekonstrukcja odszumionego sygnału czasowego za pomocą odwrotnej transformacji Fouriera (`ifft`).
3. **Okienkowanie sygnału (Windowing) i przeciek widma:**
   * Porównanie funkcji okien (m.in. okno Blackmana) w celu ograniczenia przecieku widma.
   * Analiza widmowa na rzeczywistych danych czasowych (`03900001_biosignals.csv`).
4. **Spektrogram – analiza czasowo-częstotliwościowa:**
   * Wczytywanie i przetwarzanie plików dźwiękowych `.wav` (`guitar.wav`, `guitar-echo.wav`).
   * Dzielenie nagrania na segmenty czasowe z nałożeniem okna Blackmana i obliczanie lokalnych widm FFT.
   * Wizualizacja zmian częstotliwości w czasie w postaci mapy ciepła (spektrogramu).
5. **Filtry splotowe (Convolution Filters):**
   * Implementacja filtracji przez splot w dziedzinie czasu i porównanie jej z filtracją częstotliwościową.
6. **Filtry cyfrowe FIR oraz IIR:**
   * Projektowanie i stosowanie filtrów o skończonej (FIR) oraz nieskończonej (IIR) odpowiedzi impulsowej (`scipy.signal`, `lfilter`, `filtfilt`).
7. **Część praktyczna (Ćwiczenia):**
   * Dwa zadania utrwalające materiał do samodzielnego rozwiązania.

---

## Inspiracja i źródła

Materiały oraz struktura zostały po części zaczerpnięte z książki:
* **Robert Johansson**, *Numerical Python: Scientific Computing and Data Science Applications with Numpy, SciPy and Matplotlib* (Second Edition), Apress, 2019 (ISBN: `978-1-4842-4245-2`, DOI: [10.1007/978-1-4842-4246-9](https://doi.org/10.1007/978-1-4842-4246-9)).
