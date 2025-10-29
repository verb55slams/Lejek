# 🚀 Quiz Funnel Pro - Witaj!

> Kompletny system sprzedażowy oparty na quizie. Od zera do live w 2-4 godziny.

---

## 📦 Co znajduje się w pakiecie?

Właśnie pobrałeś **kompletny lejek sprzedażowy** gotowy do wdrożenia. Oto co otrzymujesz:

### ✅ 6 Stron HTML
- `01-landing.html` - Strona startowa z CTA
- `02-quiz.html` - Quiz (7 pytań segmentacyjnych)
- `03-analyzing.html` - Animacja analizy wyników
- `04-offer.html` - Strona oferty z social proof
- `05-checkout.html` - Formularz płatności (Stripe)
- `06-thank-you.html` - Podziękowanie + onboarding

### ✅ 5 Email Templates
- `welcome.html` - Email powitalny (po zakupie)
- `onboarding-day1.html` - Dzień 1 po zakupie
- `onboarding-day3.html` - 7-dniowe wyzwanie
- `check-in-week1.html` - Check-in po tygodniu
- `abandoned-cart.html` - Dla osób bez zakupu

### ✅ Narzędzia
- `config-panel.html` - GUI do konfiguracji (bez kodowania!)
- `documentation.html` - 13 sekcji instrukcji
- `legal-pages.html` - Regulamin, Polityka Prywatności, Zwroty, Cookies
- `quick-start.html` - Instrukcja 5 kroków

---

## ⚡ Quick Start (5 minut)

### Krok 1: Otwórz Config Panel
```bash
# Otwórz plik config-panel.html w przeglądarce
```

1. Wypełnij formularz (nazwa produktu, ceny, kolory)
2. Dodaj opinie i bonusy
3. Kliknij **"Generuj Lejek"**
4. Pobierz plik `config.js`

### Krok 2: Zastosuj konfigurację
```bash
# Opcja A: Automatyczna (polecana)
# Dodaj w <head> każdego HTML:
<script src="config.js"></script>

# W sekcji CONFIG zamień wartości na:
brandName: FUNNEL_CONFIG.brandName

# Opcja B: Manualna
# Edytuj sekcję CONFIG na początku każdego HTML
```

### Krok 3: Upload do hostingu
```bash
# Framer (najłatwiejsze):
1. framer.com → Create Project
2. Insert → Code → Paste HTML każdej strony
3. Publish

# Vercel (dla developers):
1. Stwórz repo GitHub
2. vercel --prod
3. Live w 30 sekund!
```

### Krok 4: Połącz narzędzia
- **Stripe** - Płatności (stripe.com)
- **Airtable** - Baza leadów (airtable.com)
- **Zapier/n8n** - Automatyzacje
- **MailerLite** - Email marketing

### Krok 5: Test & Launch! 🎉
- Przetestuj całą ścieżkę (landing → zakup)
- Test card: 4242 4242 4242 4242
- Uruchom reklamy i zarabiaj!

---

## 📚 Pełna Dokumentacja

Otwórz `documentation.html` aby zobaczyć:

- 🏗️ Architektura systemu
- ⚙️ Setup krok po kroku (Typeform, Airtable, Stripe, etc.)
- 🚀 Deployment (Framer, Vercel, Netlify)
- 📊 Analytics (GA4, Facebook Pixel)
- 🧪 Testing checklist
- 📈 Optymalizacja konwersji
- 🔧 Troubleshooting

**Średni czas setupu:** 2-4 godziny (pierwsza instalacja)

---

## 💰 Wymagane narzędzia

### Darmowe / Pay-as-you-go:
- ✅ **Framer/Vercel** - Hosting (0 zł/mies)
- ✅ **Stripe** - Płatności (2.9% + 0.30 zł/transakcja)
- ✅ **Airtable** - Leady (0 zł do 1200 rekordów)
- ✅ **MailerLite** - Email (0 zł do 1000 subskrybentów)

### Opcjonalne:
- ⚙️ **Zapier** - Automatyzacje (20 zł/mies lub n8n za 0 zł)
- 🌐 **Domena** - Własny adres (50 zł/rok)

**Możesz zacząć za 0 zł/mies!** Płacisz tylko prowizję Stripe od sprzedaży.

---

## 🎨 Customizacja

### Zmiana kolorów:
```javascript
// W Config Panel lub ręcznie w każdym HTML:
primaryColor: "#667eea"    // Zmień na swój kolor
secondaryColor: "#764ba2"  // Zmień na swój kolor
```

### Zmiana cen:
```javascript
// W Config Panel lub w 04-offer.html:
plans: [
  { name: "Starter", oldPrice: 199, newPrice: 119 },
  { name: "Pro", oldPrice: 349, newPrice: 209 },
  { name: "VIP", oldPrice: 599, newPrice: 359 }
]
```

### Zmiana pytań quizu:
```javascript
// W 02-quiz.html, sekcja questions:
{
  number: 1,
  title: "Twoje pytanie?",
  options: [
    { icon: "💰", title: "Opcja 1", subtitle: "Opis", value: "opt1" }
  ]
}
```

---

## 📄 Strony prawne (RODO)

Otwórz `legal-pages.html` i skopiuj:

1. **Regulamin** - Zamień `[PLACEHOLDER]` na dane firmy
2. **Polityka Prywatności** - RODO compliant
3. **Warunki Zwrotu** - 14-dniowa gwarancja
4. **Polityka Cookies** - Zgodność z prawem

⚠️ **Ważne:** Skonsultuj z prawnikiem przed publikacją!

---

## 🆘 Pomoc i wsparcie

### Masz problem?

1. **Sprawdź dokumentację** - `documentation.html` → Troubleshooting
2. **Najczęstsze problemy:**
   - ❌ Webhook nie działa → Sprawdź Console (F12) → Network
   - ❌ Płatność failuje → Test mode + test card (4242...)
   - ❌ Email nie przychodzi → SPAM folder + ESP logs

3. **Email support** (Pro/Agency):
   - Pro: 30 dni email support
   - Agency: 90 dni email support
   - Email: support@quizfunnelpro.pl

---

## 🚀 Następne kroki

### Tydzień 1: Setup
- [ ] Skonfiguruj lejek (Config Panel)
- [ ] Upload do hostingu
- [ ] Połącz Stripe + Airtable
- [ ] Setup email templates
- [ ] Test end-to-end

### Tydzień 2: Launch
- [ ] Dodaj Google Analytics
- [ ] Setup Facebook Pixel
- [ ] Uruchom pierwsze reklamy
- [ ] Monitor konwersji

### Tydzień 3-4: Optymalizacja
- [ ] A/B test headlines
- [ ] Test różnych price points
- [ ] Dodaj exit intent popup
- [ ] Retargeting campaign

### Miesiąc 2+: Skalowanie
- [ ] Zwiększ budżet reklam
- [ ] Dodaj upsell
- [ ] Program afiliacyjny
- [ ] Expand to Google Ads

---

## 📊 Benchmarki konwersji

Czego się spodziewać (cold traffic):

- Landing → Quiz: **>40%**
- Quiz → Complete: **>70%**
- Complete → View Offer: **~100%** (auto-redirect)
- View Offer → Checkout: **10-25%**
- Checkout → Purchase: **30-50%**

**Overall: Landing → Purchase: 2-6%**

> 💡 **Pro tip:** 3% ogólnej konwersji = świetny wynik!

---

## 💎 Pro Tips

### Zwiększ konwersję:
1. **Exit intent popup** - Dodatkowa zniżka 10% gdy user chce wyjść
2. **Skróć countdown** - Z 10 min → 5 min = większa urgency
3. **Video testimonials** - 1 video > 10 tekstowych opinii
4. **Sticky CTA** - Button zawsze widoczny na mobile
5. **FAQ section** - Odpowiedz na obiekcje przed cenami

### Oszczędź czas:
1. Użyj **Stripe Payment Links** zamiast custom checkout (zero kodowania)
2. **n8n self-hosted** zamiast Zapier (0 zł vs 240 zł/rok)
3. **Tally** zamiast Typeform (0 zł, bez limitów)

### Zarabiaj więcej:
1. **Price anchoring** - Zawsze pokazuj cenę przed rabatem
2. **Upsell na thank you** - 20-30% kupujących weźmie dodatkowy produkt
3. **Abandoned cart email** - Odzyskaj 10-20% "zgubionej" sprzedaży

---

## 📞 Kontakt

- **Email:** support@quizfunnelpro.pl
- **Dokumentacja:** documentation.html
- **Updates:** Lifetime access - dostaniesz emailem

---

## ⚖️ Licencja

### Starter / Pro:
- ✅ Użytek komercyjny (Twoje produkty)
- ✅ Unlimited websites
- ✅ Modyfikacje dozwolone
- ❌ Odsprzedaż jako szablon
- ❌ Sublicencjonowanie

### Agency (White Label):
- ✅ Wszystko z Pro +
- ✅ **Odsprzedaż klientom**
- ✅ **Usunięcie brandingu**
- ✅ **Unlimited clients**
- ✅ Przedstawienie jako własne
- ❌ Odsprzedaż jako szablon na marketplace

---

## 🎉 Gratulacje!

Masz wszystko czego potrzebujesz do uruchomienia 7-cyfrowego biznesu.

**Co developerzy tworzą przez 3-6 miesięcy za 20,000-30,000 zł, Ty masz gotowe w 2-4 godziny.**

Czas działać! 🚀

---

## 📌 Quick Links

- 🎨 [Config Panel](config-panel.html) - Zacznij tutaj
- 📚 [Dokumentacja](documentation.html) - Pełna instrukcja
- ⚖️ [Strony prawne](legal-pages.html) - Regulamin, RODO
- 🚀 [Quick Start Guide](quick-start.html) - 5 kroków

---

**Quiz Funnel Pro** © 2025 | support@quizfunnelpro.pl

*Pytania? Problemy? Otwórz documentation.html → Troubleshooting*