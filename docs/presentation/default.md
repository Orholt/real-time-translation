---
marp: true
title: Wielojęzyczne Ogłoszenia Pociągowe w Czasie Rzeczywistym
description: 10‑slajdowa prezentacja systemu (marketing + architektura)
paginate: true
theme: default
footer: © EchoTravel – 2025
style: |
  section {
    font-size: 30px;
  }
  h1, h2 {
    color: #1352A2;
  }
---

![width:500](echotravel.png)
# EchoTravel

## Czytelne ogłoszenia dla każdego pasażera – natychmiast, w jego języku


Autor: Zespół  
Data: 19.09.2025

---
## 1. Problem na Kolei

- Ogłoszenia głosowe bywają niezrozumiałe (szum, akustyka)  
- Turystom i cudzoziemcom brakuje natychmiastowego tłumaczenia  
- Aplikacje mobilne przewoźników są ciężkie i rzadko aktualizowane  
- Brak granularności: wszyscy słyszą wszystko, nawet gdy dotyczy innej części składu  
- Opóźnienia i zmiany torów wymagają szybkiej, precyzyjnej komunikacji

---
## 2. Rozwiązanie

Lekki system ogłoszeń: maszynista / konduktor nagrywa krótkie audio → system transkrybuje, tłumaczy i wysyła tekst w czasie rzeczywistym do pasażerów w danym pociągu / konkretnym wagonie.

Pasażer: skanuje QR w wagonie → wybiera język → otrzymuje live feed ogłoszeń (tekst + opcjonalnie odtworzenie TTS).

---
## 3. Wartość dla Pasażera

- Natychmiastowe, czytelne ogłoszenia w wybranym języku  
- Bez konieczności instalowania aplikacji (tylko przeglądarka)  
- Precyzja: tylko komunikaty dotyczące mojego pociągu / wagonu  
- Zwiększone poczucie bezpieczeństwa i kontroli  
- Dostępność dla osób z ubytkiem słuchu (tekst)

---
## 4. Wartość dla Przewoźnika

- Lepsza jakość obsługi pasażera (NPS / satysfakcja)  
- Redukcja obciążenia personelu pytaniami  
- Spójność komunikacji w sytuacjach krytycznych  
- Niższy próg wdrożenia: brak instalacji po stronie pasażera  
- Skalowalność na wiele linii bez duplikacji aplikacji

---
## 5. Architektura (Wysoki Poziom)

```
[Maszynista] -> (Audio) -> [.NET API] -> (HTTP) -> [FastAPI STT + Whisper]
                                  |-> (Azure Translator)
                                  |-> (SignalR) -> Pasażerowie (grupy train.{id}[.car.{id}])
                                  |-> (Opcj.) TTS
```

Zasady: porty i adaptery (oddzielona logika ogłoszeń), proste grupowanie SignalR, wymienialny moduł STT.

---
## 6. Kluczowe Elementy Techniczne

- ASP.NET Core API + SignalR (push w czasie rzeczywistym)  
- Grupy: train.{trainId} oraz opcjonalnie train.{trainId}.car.{carId}  
- FastAPI + Whisper STT (z wykrywaniem mowy)  
- ISttClient + adapter (FastApiSttClient) → łatwa wymiana silnika  
- Translator (Azure Cognitive Services) – izolowany komponent  
- Możliwość dodania cache tłumaczeń / fallback językowych

---
## 7. Korzyści Operacyjne

- Minimalny onboarding (QR w wagonie)  
- Szybsze rozwiązywanie zakłóceń (opóźnienia, zmiany peronu)  
- Ujednolicenie formatów ogłoszeń  
- Możliwość raportów (czas reakcji, liczba komunikatów)  
- Fundament pod analitykę przepływów pasażerskich

---
## 8. Przepływ (Flow Uproszczony)

1. Personel nagrywa komunikat (UI / urządzenie mobilne)  
2. Audio wysyłane do API (.NET)  
3. API deleguje transkrypcję do mikroserwisu STT  
4. Tekst → Translator (Azure) → wielojęzyczne warianty  
5. SignalR publikuje do odpowiednich grup  
6. Pasażer widzi komunikat (język preferowany; fallback jeśli brak)  
7. (Opcja) Logowanie metryk + archiwizacja
---
## 9. Wezwanie do Działania

Szukamy partnera pilotażowego (linia / odcinek) do walidacji MVP.  
Gotowi do szybkiego wdrożenia w środowisku testowym.  

Następny krok: wybór pilota i parametry KPI.

Kontakt: contact@example.com
