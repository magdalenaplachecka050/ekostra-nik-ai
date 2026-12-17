<!-- Szablon README dla projektu końcowego kursu Building AI (Reaktor Innovations i University of Helsinki) -->

# EkoStrażnik AI – Wczesne wykrywanie dzikich wysypisk

Budowanie projektu kursu AI (Final project for the Building AI course)

## Podsumowanie

EkoStrażnik AI to system wykorzystujący analizę obrazu i dane przestrzenne do wykrywania wczesnych oznak powstawania dzikich wysypisk śmieci w lasach oraz na obrzeżach miast. Pomaga gminom i wolontariuszom szybciej reagować, zanim problem stanie się kosztowny i niebezpieczny dla środowiska.

## Tło (Background)

Dzikie wysypiska śmieci to powszechny problem zarówno w Polsce, jak i na całym świecie. Co roku w lasach i na nieużytkach lądują tony odpadów budowlanych, elektrośmieci oraz plastików, które zatruwają glebę i wody gruntowe oraz stanowią zagrożenie pożarowe.

Problem ten często rozwija się metodą „rozbitej szyby” – jeśli w danym miejscu pojawi się kilka pierwszych worków ze śmieciami, inni szybko zaczynają dokładać kolejne. W rezultacie gminy ponoszą ogromne koszty sprzątania, gdy wysypisko jest już duże.

**Dlaczego to ważne?**
* Chroni lokalną przyrodę i zwierzęta przed toksynami oraz mikroplastikiem.
* Obniża koszty ponoszone przez samorządy (sprzątanie małego punktu jest znacznie tańsze niż rekultywacja dużego wysypiska).
* Angażuje lokalną społeczność w dbanie o wspólne otoczenie.

## Jak to jest używane? (How is it used?)

Rozwiązanie jest skierowane do trzech grup użytkowników:
1. **Mieszkańców i spacerowiczów** – którzy mogą przez prostą aplikację lub formularz przesłać zdjęcie podejrzanego miejsca wraz z lokalizacją GPS.
2. **Służb leśnych i straży miejskiej** – które otrzymują cotygodniową mapę „gorących punktów” (heatmapę) z priorytetem interwencji.
3. **Lokalnych grup wolontariuszy** – planujących społeczne akcje sprzątania lasów.

**Przykładowy przebieg działania:**
1. Użytkownik lub kamera (fotopułapka) wysyła zdjęcie.
2. Model AI rozpoznaje rodzaj odpadów (np. gruz, opony, opony, odpady komunalne, elektrośmieci) i ocenia ich przybliżoną objętość.
3. System łączy zgłoszenie z danymi mapowymi (odległość od drogi, lasu, wcześniejsze zgłoszenia) i nadaje mu priorytet.

```python
# Przykładowy uproszczony algorytm obliczania priorytetu interwencji
def calculate_priority(waste_type, near_water, reports_count):
    base_score = {
        "elektrosmieci": 9,
        "opony": 7,
        "gruz": 6,
        "plastik": 5
    }.get(waste_type, 3)

    water_bonus = 3 if near_water else 0
    return base_score + water_bonus + reports_count

score = calculate_priority("elektrosmieci", near_water=True, reports_count=2)
print(f"Priorytet interwencji: {score}/15")
