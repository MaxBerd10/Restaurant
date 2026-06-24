# Restaurant POS (stolovaya modeli)

Kassir taom bosadi → narx avtomatik hisoblanadi → to'lov + qaytim → smena/kun/oy hisoboti.
Django 6 + DRF. Frontend keyin Next.js bilan ulanadi.

## App'lar
- **accounts** — rolli User (kassir/menejer/admin)
- **menu** — Category, Product (dona/kg, sotuvda bor/yo'q)
- **shifts** — kassa smenasi, kamomad hisobi
- **orders** — Order + OrderItem (snapshot narx bilan)
- **payments** — to'lov (naqd/karta/click/payme), qaytim
- **inventory** — Ingredient + RecipeItem (ombor/retsept, 2-bosqich)

## Ishga tushirish

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # SECRET_KEY ni o'zgartir
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Admin: http://127.0.0.1:8000/admin/

## Holat
- [x] Modellar + admin (ishlaydi, smoke-test o'tdi)
- [ ] DRF: serializers + viewsets
- [ ] Chek yaratish servisi (transaction + daily_number)
- [ ] Hisobot endpointlari
- [ ] Ombor: sotuvda ingredient kamayishi
- [ ] Next.js frontend (kassir ekrani)

## Eslatma (production)
- `DEBUG=False` shart — DEBUG=True bilan deploy qilma.
- PostgreSQL ga o't (.env da DB_* sozla).
# Restaurant
