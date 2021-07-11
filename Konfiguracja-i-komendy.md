# Komendy i uprawnienia

| Komenda | Aliasy | Uprawnienie | Opis |
| --- | --- | --- | --- |
| /znajdzserwer | /odbierzzalajka /znajdzserwerodbierz | znajdzserwer.use | Pozwala odebrać nagrodę za polubienie serwera |
| | | znajdzserwer.cooldown.bypass | Pomija cooldown na powyższe komendy |

# Konfiguracja pliku config.yml

```yaml
settings:
  #Adres IP Twojego serwera na znajdzserwer.pl
  #Jeżeli będzie nieprawidłowy, nie będzie można odebrać nagród
  #Adres można łatwo znaleźć, po kliknięciu w swój serwer na liście serwerów, wyświetli się obok napisu "Adres IP"
  address: "example.com"
  #Lista komend, jakie zostaną wykonane podczas odbierania nagrody za polubienie (jeżeli będzie wszystko poprawnie)
  #Zmienna %player% to nick gracza, który wywołał komendę
  #Komendy wywołuje konsola
  #Nie należy wpisywać komend z slashem (/)
  rewardCommands:
    - 'eco give %player% 200'
    - 'bc %player% dał like serwerowi na znajdzserwer.pl!'
  #Jak często można używać komendy?
  #Chodzi o to, aby gracze nie spamili komendą
  #Czas podawany w sekundach
  #Aby ktoś nie musiał czekać, nadaj mu uprawnienie znajdzserwer.cooldown.bypass
  cooldown: 30
  #Jak często zapisywać dane do pliku?
  #Jest to forma backupu w przypadku gdyby coś wywaliło serwer
  #Czas podawany w sekundach
  saveData: 600

#Formatowanie kolorów za pomocą znaku &
messages:
  #Prefix pojawia się przed każdą wiadomością
  prefix: "&7[&6&lZnajdzSerwer.pl&7] "
  #Uprawnienie do wywołania komendy /dajlajka - znajdzserwer.use
  noPerm: "&cNie masz uprawnień do tej komendy!"
  #Treść podczas wystąpienia błędu, numer błędu pojawi się w konsoli
  connectError: "&cWystapił problem podczas wykonania zapytania. Skontaktuj się z adminem!"
  #%time% wyświetli liczbę sekund
  cooldownError: "&cMożesz wywołać komendę dopiero za %time% sekund"
  #Wiadomość, gdy gracz nie polubił serwera
  noLiked: "&cNie polubiłeś jeszcze serwera! Wejdź na ZnajdzSerwer.pl i polub go!"
  #%date% wyświetli datę kiedy można odebrać nagroda. Format to rok-miesiąc-dzień godzina:minuta:sekunda
  liked: "&cMożesz odebrać nagrodę za polubienie serwera ponownie dopiero %date%"
  #Treść gdy gracz da lajka poprawnie i odbierze nagrodę
  success: "&aOtrzymałeś nagrodę za polubienie serwera!"
```

# Plik data.yml

Plik ten przechowuje informacje o czasie, kiedy ktoś ostatnio dał like serwerowi. Like można dawać co 24h, dlatego też plugin sam to sprawdza i gdy gracz nie może jeszcze tego zrobić, wyświetli mu komunikat z datą i godziną o której będzie mógł tego dokonać. 
Nie edytuj tego pliku, ani nie usuwaj w trakcie działania serwera!

Jeżeli gracz dał like na stronie serwera, to nie będzie mógł tego zrobić poprzez plugin. Wyświetli mu informacje o błędzie.