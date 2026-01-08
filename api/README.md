## API Laravel (PaymentMultiProvider)

Projeto Laravel focado em API (PHP 8.3), já com rota de health simples e sem frontend/Vite.

### Requisitos
- PHP 8.3 com extensões comuns (openssl, pdo, mbstring, tokenizer, xml, curl, bcmath, fileinfo)
- Composer 2+

### Setup rápido
1. Instalar dependências (se necessário):
	```
	composer install
	```
2. Criar `.env` (caso ainda não exista):
	```
	copy .env.example .env
	```
3. Gerar chave da aplicação (se ainda não tiver):
	```
	php artisan key:generate
	```
4. Banco local: por padrão usa `database/database.sqlite` (já criado na instalação). Ajuste `DB_CONNECTION` no `.env` se quiser outro banco e rode migrações:
	```
	php artisan migrate
	```

### Rodar local
```bash
php artisan serve --host=127.0.0.1 --port=8000
```

### Endpoint disponível
- GET `/api/ping` → retorna `{"status":"ok"}`

### Notas
- Apenas API: web routes estão desabilitadas em `bootstrap/app.php` e não há assets/frontend.
- Para criar novos endpoints, edite `routes/api.php` e eles serão servidos sob o prefixo `/api`.
