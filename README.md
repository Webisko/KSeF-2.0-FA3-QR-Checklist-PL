# KSeF 2.0 / FA(3) — Techniczna Checklista Walidacji, Kodów QR Offline24 i Korekt Technicznych (PL)

Praktyczna ściąga techniczno-prawna dla programistów, integratorów ERP, biur rachunkowych oraz przedsiębiorców wdrażających **KSeF 2.0** i strukturę logiczną **FA(3)** (stan na grudzień 2026 r.).

👉 **Przetestuj własny plik XML FA(3) lokalnie w przeglądarce (100% Zero-Server, bez logowania):** [ksefstudio.pl/app](https://ksefstudio.pl/app)

---

## 1. Najczęstsze przyczyny odrzucenia pliku XML FA(3) przez bramkę KSeF 2.0

* **Ukryty znacznik `UTF-8 BOM` (`EF BB BF`):** potrafi zmienić skrót SHA-256 i spowodować odrzucenie dokumentu lub niezgodność kodu QR. Plik XML zawsze zapisuj jako **UTF-8 bez BOM**.
* **Atrybut `kodSystemowy` w `KodFormularza`:** wymaga dokładnie spacji: `kodSystemowy="FA (3)"` oraz przestrzeni nazw `http://crd.gov.pl/wzor/2025/06/25/13775/`.
* **Obowiązkowe pola `JST` i `GV` w `Podmiot2`:** wpisanie `1` wymaga dodania węzła `Podmiot3` z odpowiednią rolą (`8` dla JST – odbiorca, `10` dla członka grupy VAT – odbiorca).
* **Zwolnienie z VAT (`P_19`):** ustawienie `P_19=1` wymaga podania podstawy prawnej w `P_19A`, `P_19B` lub `P_19C` oraz spójnej stawki `zw` i sumy w `P_13_7`.
* **Rozbieżności sum `FaWiersz` z `P_13`, `P_14` i `P_15`:** brak uzgodnienia w precyzji groszowej.

## 2. Dwa kody QR w trybach offline (`offline24`, niedostępność, awaria)

* **Tokeny online a Certyfikat MCU Typ 2:** nawet przy przedłużeniu ważności tokenów autoryzacyjnych online, **tokeny nigdy nie obsługują trybów offline**. Do podpisania drugiego kodu QR (`CERTYFIKAT`) bezwzględnie wymagany jest **Certyfikat KSeF typu 2 (`offline`)** z modułu MCU (rekomendowany klucz: **ECDSA P-256**, 86 znaków podpisu zamiast 342 w RSA-PSS).
* **Ciąg do podpisu (`payloadToSign`):** wyliczany **bez prefiksu `https://`** oraz **bez końcowego ukośnika `/`**.
* **Napisy pod kodami QR (kluczowy detal MF):**
  * **Potwierdzenie transakcji (krajowe B2B z polskim NIP):** 2 kody QR drukowane **bez napisów tekstowych pod kodami**.
  * **Wizualizacja faktury offline (art. 106gb ust. 4 — zagranica, B2C, bez NIP):** 2 kody QR z etykietami `OFFLINE` oraz `CERTYFIKAT`.

## 3. Korekta techniczna faktury offline (`hashOfCorrectedInvoice`)

* Stosowana wyłącznie wtedy, gdy faktura wydana klientowi w trybie offline została odrzucona przez KSeF z przyczyn technicznych (nie otrzymała numeru KSeF — nie można wystawić zwykłej korekty `KOR`).
* Pole `hashOfCorrectedInvoice` w API KSeF 2.0 (wysyłka z `offlineMode: true`) wymaga **44-znakowego standardowego Base64** (z paddingiem `=`, NIE Base64URL jak w kodach QR!), liczonego zawsze z surowych bajtów **pierwotnie odrzuconego pliku XML (`v1`)**.

## 4. Wizualizacja PDF a ryzyko art. 108 ust. 1 VAT

* Po interpretacji KIS z **05.05.2026 r.** (`0114-KDIP1-2.4012.88.2026.1.RST`) sam kod QR nie chroni wydruku PDF, jeśli różni się merytorycznie od XML.
* Nowsza linia KIS od **15.07.2026 r.** (`0112-KDIL1-3.4012.317.2026.1.ŁW`) dopuszcza drobne dane pomocnicze (nr rejestracyjny, nr zamówienia, kod klienta), o ile nie zmieniają art. 106e ani kwot VAT — ale rozbudowane kosztorysy nadal bezpieczniej wydzielać na osobną stronę jako załącznik handlowy z klauzulą wyłączającą art. 2 pkt 31 ustawy o VAT.

---

## Darmowe narzędzia lokalne (bez wysyłki plików na serwer)

* **Wizualizator XML FA(3) -> PDF 1:1 i walidator 3-warstwowy:** [ksefstudio.pl/app](https://ksefstudio.pl/app)
* **Weryfikator certyfikatu MCU (Typ 1 vs Typ 2) i terminy Offline24:** [ksefstudio.pl/offline24](https://ksefstudio.pl/offline24)
* **Skaner ryzyka art. 108 VAT:** [ksefstudio.pl/skaner-art-108](https://ksefstudio.pl/skaner-art-108)
* **31 lokalnych kalkulatorów KSeF 2.0 / FA(3):** [ksefstudio.pl/kalkulatory](https://ksefstudio.pl/kalkulatory)

---

## Licencja

Materiały edukacyjne, checklista oraz pliki testowe XML w tym repozytorium są udostępnione na licencji **MIT**. Kod źródłowy aplikacji komercyjnej **KSeF Studio** (`ksefstudio.pl`) jest oprogramowaniem własnościowym (closed-source).
