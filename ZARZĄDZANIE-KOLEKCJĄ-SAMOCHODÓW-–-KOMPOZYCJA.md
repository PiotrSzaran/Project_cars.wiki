Klasa Engine posiada pola składowe type
(enum EngineType o wartościach DIESEL, GASOLINE, LPG) oraz power
(liczba po przecinku nieujemna).

Klasa Wheel posiada pola składowe model (napis
składający się tylko i wyłącznie z dużych liter i białych znaków),
size (liczba całkowita większa nieujemna) oraz type (enum TyreType o
wartościach WINTER, SUMMER)

Klasa CarBody posiada pola składowe color
(enum CarBodyColor o wartościach BLACK, SILVER, WHITE, RED, BLUE,
GREEN), type (enum CarBodyType o wartościach SEDAN, HATCHBACK,
COMBI) oraz listę elementów wyposażenia nadwozia components (każdy
napis powinien składać się tylko i wyłącznie z dużych liter oraz
białych znaków).

Klasa Car posiada pola model (napis składający się tylko i
wyłącznie z dużych liter oraz białych znaków), price (wartość
nieujemna), mileage (liczba całkowita nieujemna), engine (referencja
klasy Engine), carBody (referencja klasy CarBody) oraz wheel
(referencja klasy Wheel). Klasa Car posiada konstruktor argumentowy,
który przyjmuje jako argument nazwę pliku przechowującego dane
samochodu w formacie JSON.

Klasa CarService posiada pole składowe cars, które reprezentuje
kolekcję elementów typu Car. Kolekcja nie posiada duplikatów. Klasa
posiada konstruktor argumentowy. Argumentem konstruktora jest
kolekcja napisów, która przechowuje nazwy plików JSON, z których
zostaną pobrane dane dla kolejnych elementów kolekcji cars.