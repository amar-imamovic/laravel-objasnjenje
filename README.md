# Laravel Instalacija + Objašnjenje + Korisni Linkovi

## Sadrzaj

- [Instalacija](#instalacija)
- [Dokumentacija](#dokumentacija)
- [Korisni linkovi](#korisni-linkovi)


## Instalacija

Pratite korake ispod za instalaciju i podešavanje Laravela na Windows operativnom sistemu.

---

## 1. Instalacija VS Code-a

Preuzmite:
https://code.visualstudio.com/download

---

## 2. Instalacija Git-a

Preuzmite:
https://github.com/git-for-windows/git/releases/download/v2.53.0.windows.2/Git-2.53.0.2-64-bit.exe

---

## 3. Instalacija Node.js-a

Preuzmite:
https://nodejs.org/dist/v24.14.0/node-v24.14.0-x64.msi

### 3.1 Omogućavanje npm-a u VS Code-u

Otvorite PowerShell i unesite:

    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

---

## 4. Instalacija Laragon-a

Preuzmite:
https://laragon.org/download

### 4.1 Pokretanje instalacije

- Kliknite "More Info"
- Zatim "Run Anyway"
- Nakon instalacije uradite restart računara

### 4.2 Pokretanje Laragon-a

- Pokrenite Laragon
- Kliknite "Start All"
- Dozvolite mrežne pristupe

### 4.3 Provjera

- Kliknite na "Web" dugme

![Laragon Web](./Laragon-Web.PNG)

### 4.4 php.ini Konfiguracija

- Otvorite u VSCODU file sa slike ispod
![Laragon Web](php-ini-lokacija.PNG)
-
- Modifikujte linije kao na slici ispod ( skinite ";" sa dole navedenih linija)
-
![Laragon Web](php-ini-configuracija.PNG)

---

## 5. Instalacija Composer-a

Preuzmite:
https://getcomposer.org/Composer-Setup.exe

### 5.1 Instalacija

- Pokrenite installer
![Composer Instalacija](./composer-odabir-php.PNG)

### 5.2 Odabir PHP-a

- Odaberite php.exe iz Laragon-a

![Odabir PHP.EXE](./composer-php-lokacija.PNG)

---

## 6. Instalacija Laravel Installer-a

Otvorite terminal i unesite:

    composer global require laravel/installer

---

## 7. Kreiranje Laravel projekta

### 7.1 Otvorite VS Code

- File → Open Folder
- This PC → Local Disk (C:) → laragon → www

### 7.2 Obrišite fajl

- Obrišite index.php

### 7.3 Otvorite terminal

- U VS Code-u pritisnite CTRL + ~ ( Prva tipka lijevo pored broja "1" na tastaturi )
- Ili otvorite terminal u folderu:
  C:\laragon\www

### 7.4 Kreiranje projekta

U terminalu unesite:

    laravel new naziv-projekta

---

## 7.5 Odgovori na pitanja u terminalu

- Which starter kit would you like to install  
  ENTER

- Which testing framework do you prefer  
  ENTER

- Do you want to install Laravel Boost to improve AI assisted coding?  
  ENTER

**** Sačekajte da se fajlovi generišu ****

- Which database will your application use?  
  sqlite

**** Sačekajte da se fajlovi generišu ****

- Would you like to run npm install and npm run build?  
  yes

---

## 7.6 Pokretanje projekta

### Ulazak u projekat

    cd naziv-projekta

### Pokretanje

    composer run dev

### Otvaranje u browseru

Posjetite:
http://127.0.0.1:8000/

Trebala bi se prikazati Laravel početna stranica

![Laravel Aplikacija u Web Browseru ](./laravel-pokretanje-projekta.PNG)

## 7.7 Instalacija dodatnih laravel paketa

### U vec otvoreni terminal kucate

    composer require laravel/breeze --dev

### U vec otvoreni terminal kucate ( Ukucajte "blade", ostalo ENTER )

    php artisan breeze:install

### U slucaju da se desi neka greska sa PHP BOOST kucate slijedece komande

    rm bootstrap/cache/config.php

    rm bootstrap/cache/services.php

    php artisan cache:clear

    php artisan config:clear

    php artisan boost:update --ansi   ( SVE ENTER )

    php artisan breeze:install

### Laravel Breeze je instaliran

    Ovo je paket koji doda opciju loginovanja, registrovanja korisnika da ne morate to rucno kucat

![Laravel Breeze Instaliran ](larave-breeze-instaliran.PNG)



## Dokumentacija