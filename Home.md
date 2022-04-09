# Dokumentacja projektu mobilnego dyspensera leków dla osób starszych

## System Dyspenserów
Głównym elementem robota jest system dyspenserów. Składa się on z 5 zbiorników, każdy z dozownikiem. W każdym ze zbiorników znajdują się lekarstwa jednego typu. O zadanej godzinie z każdego z ze zbiorników dozowniki pobierają odpowiednią, także wcześniej zadaną ilość lekarstw, wrzucając je do wspólnego zbiornika (kubka). System ten zapobiega pomyłkom i zdejmuje z seniorów konieczność pamiętania i dbania o przyjmowanie lekarstw. Może to być szczególnie przydatne w przypadku osób z chorobami typu Alzheimer, utrudniającymi zapamiętywanie. Dodatkowo, fakt że dawka jest automatycznie przygotowywana pomaga w przypadku osób z chorobami ruchowymi uniemożliwiającymi precyzyjną manipulację przedmiotami (typu choroba Parkinsona), ponieważ osoby starsze nie muszą codzienne wyciągać tabletek z pudełek.

System dyspenserów opiera się na serwach obracających się o 90 stopni i z powrotem, co powoduje przeniesienie tabletki ze zbiornika do kubka. Serwa sterowane są za pomocą sterownika Polulu Maestro 6.

### Dokumentacja

 * [Kod wraz z dokumentacją] (https://github.com/matizacion/BHL_HARDWARE_PIRACI_Z_SVARTALFHEIMU/blob/main/pillcontroler.py)
 * [Sterownik Polulu Maestro 6](https://botland.com.pl/sterowniki-serw/67-sterownik-serw-micro-maestro-usb-6-kanalowy-pololu-1350-5904422367893.html) + [dedykowana biblioteka](https://github.com/matizacion/BHL_HARDWARE_PIRACI_Z_SVARTALFHEIMU/blob/main/maestro.py)
 * [CAD]()


## System Alarmowy
W ramach robota zaimplementowany jest system alarmowy, który w czasie przyjmowania leków, informuje o tym fakcie za pomocą migającej diody (i alarmu dźwiękowego).

## Napęd różnicowy
Dodatkowo, w czasie podawania lekarstw robot z dozownikiem przemieszcza się do ustalonego punktu, aby poinformować seniora o konieczności przyjęcia leków. Seniorzy mogą mieć problemy z poruszaniem się w czym przemieszczający się robot może znacznie pomóc. Mogą także być przygłusi lub lekko ślepi. Może to spowodować że nie zauważą/usłyszą systemów alarmowych na stacjonarnym urządzeniu.

### Dokumentacja

* [Kod wraz z dokumentacją](https://github.com/matizacion/BHL_HARDWARE_PIRACI_Z_SVARTALFHEIMU/blob/main/motor.py)
* [Silnik](https://botland.com.pl/silniki-dc-katowe-z-przekladnia/3696-kolo-silnik-65x26mm-5v-z-przekladnia-48-1-5903351248129.html)
* [Sterownik](https://botland.com.pl/sterowniki-silnikow-moduly/32-tb6612fng-dwukanalowy-sterownik-silnikow-135v-1a-pololu-713-5904422307738.html)
* Pliki CAD

## System poszukiwania seniora
niezaimpementowane - TODO
Seniorzy, pomimo chorób ruchowych, niekoniecznie zawsze muszą przesiadywać zawsze o tej samej porze w tym samym miejscu. Dlatego system wizyjny poszukujący seniora w mieszkaniu może znacznie zwiększyć skuteczność docierania robota do seniora na czas.

## Aplikacja mobilna
Do poprawnego działania robot ten wymaga zaprogramowania, np. przez osobę bliską czy lekarza przepisującego/aptekarza wydającego leki. Programowanie odbywa się za pomocą towarzyszącej aplikacji mobilnej. Aplikacja pozwala na:
 1) wpisanie obecnego stanu ilościowego poszczególnych leków w poszczególnych zbiornikach
 2) dodanie lekarstwa do poszczególnej godziny

### Dokumentacja
 * [Kod](https://github.com/matizacion/BHL_HARDWARE_PIRACI_Z_SVARTALFHEIMU/tree/main/unity_code)

## Modem GSM
Niezaimplementowane - TODO
Robot miałby możliwość dzwonienia w dwóch przypadkach:
 1) Do osoby bliskiej/ opiekuna - W razie nie wzięcia leków
 2) Do apteki/ lekarza - w razie skończenia zapasu leków

