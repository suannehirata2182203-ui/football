# Mój Dziennik z Mistrzostw Świata 2025

Osobisty dziennik bolelśnika z doświadczeniami z Mistrzostw Świata w Piłce Nożnej 2025.

## 🚀 Deployment na Railway

Projekt jest gotowy do wdrożenia na [Railway](https://railway.com/).

### Kroki wdrożenia:

1. **Zaloguj się na Railway**
   - Przejdź na [railway.com](https://railway.com/)
   - Zaloguj się przez GitHub

2. **Utwórz nowy projekt**
   - Kliknij "New Project"
   - Wybierz "Deploy from GitHub Repo"
   - Wybierz repozytorium: `suannehirata2182203-ui/football`

3. **Railway automatycznie wykryje konfigurację**
   - Railway użyje `nixpacks.toml` do konfiguracji
   - Zainstaluje zależności z `package.json`
   - Uruchomi serwer Express z `server.js`

4. **Dodaj zmienną środowiskową (opcjonalnie)**
   - PORT jest automatycznie ustawiany przez Railway
   - Jeśli potrzebujesz innego portu, dodaj zmienną `PORT` w ustawieniach projektu

5. **Dodaj domenę (opcjonalnie)**
   - W ustawieniach projektu możesz dodać własną domenę
   - Railway automatycznie skonfiguruje SSL

## 📁 Struktura projektu

```
├── site.html              # Strona główna
├── artykul-1.html         # Artykuł 1: Atmosfera na Stadionie
├── artykul-2.html         # Artykuł 2: Spotkania z Fanami
├── artykul-3.html         # Artykuł 3: Emocje z Meczów
├── o-mnie.html            # Strona "O Mnie"
├── kontakt.html           # Strona kontaktowa
├── policy.html            # Polityka prywatności
├── styles.css             # Style CSS
├── script.js              # JavaScript
├── server.js              # Serwer Express dla Railway
├── package.json           # Zależności Node.js
├── nixpacks.toml          # Konfiguracja Railway
├── sitemap.xml            # Mapa strony
├── robots.txt             # Plik dla robotów
└── favicon.jpg            # Ikona strony
```

## 🛠️ Lokalne uruchomienie

```bash
# Zainstaluj zależności
npm install

# Uruchom serwer
npm start

# Strona będzie dostępna na http://localhost:3000
```

## 📝 Funkcje

- ✅ Responsywny design
- ✅ Cookie banner (tylko na stronie głównej)
- ✅ PageLoader przy przejściach
- ✅ Burger menu dla urządzeń mobilnych
- ✅ SEO optymalizacja (Schema.org, sitemap.xml, robots.txt)
- ✅ Semantyczne tagi HTML5
- ✅ ARIA atrybuty dla dostępności
- ✅ Gotowe do wdrożenia na Railway

## 📄 Licencja

MIT License

## 👤 Autor

Marek Kowalski
