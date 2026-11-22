# Telegram-бот через прокси на Cloudflare Workers

*If the monitoring server cannot reach `api.telegram.org`, set `ALLOWED_IP` to the server's public outbound IP, deploy the Worker below, and test it from that server. Set `SRVMON_TELEGRAM_API=https://<worker>.<subdomain>.workers.dev` in `/opt/srvmon/.env`, then run `docker compose up -d server`.*

С российских хостингов `api.telegram.org` часто недоступен: запросы бота висят до таймаута, а в панели (алерты → telegram-бот) при проверке токена пишется «нет связи с Bot API». srvmon умеет ходить в Bot API через прокси: адрес задаётся переменной `SRVMON_TELEGRAM_API`. Проще всего поднять такой прокси бесплатно на Cloudflare Workers.

## Как это работает

srvmon отправляет запросы вида `<SRVMON_TELEGRAM_API>/bot<токен>/<метод>`. Worker сверяет публичный IP клиента из заголовка `CF-Connecting-IP`, который добавляет Cloudflare. Он принимает только HTTPS-запросы `GET` и `POST` с путём, начинающимся с `/bot`, и пересылает их на `https://api.telegram.org` без кэширования. Токен бота передаётся в пути запроса, поэтому исключите полные URL из журналов.

## 1. Создать Worker

1. Зарегистрируйтесь на [dash.cloudflare.com](https://dash.cloudflare.com) (бесплатного плана хватает: 100 000 запросов в сутки, бот делает несколько тысяч).
2. **Workers & Pages** → **Create** → **Create Worker** (шаблон «Hello World»). Задайте имя, например `tg-proxy`, и нажмите **Deploy**.
3. В **Edit code** вставьте код ниже и замените `1.1.1.1` в `ALLOWED_IP` на публичный исходящий IP сервера мониторинга, который видит Cloudflare. Если сервер выходит в интернет через NAT или прокси, укажите его внешний адрес. Сохраните изменения кнопкой **Deploy**.

```js
const ALLOWED_IP = "1.1.1.1";

export default {
  async fetch(req) {
    // Проверяем IP, который передаёт Cloudflare.
    // Отсутствующий заголовок также означает отказ.
    if (req.headers.get("CF-Connecting-IP") !== ALLOWED_IP) {
      return new Response("Forbidden", {
        status: 403,
        headers: { "Cache-Control": "no-store" },
      });
    }

    const url = new URL(req.url);

    // Принимаем запросы только по HTTPS.
    if (url.protocol !== "https:") {
      return new Response("HTTPS required", { status: 400 });
    }

    if (!url.pathname.startsWith("/bot")) {
      return new Response("Not found", { status: 404 });
    }

    if (req.method !== "GET" && req.method !== "POST") {
      return new Response("Method not allowed", {
        status: 405,
        headers: { Allow: "GET, POST" },
      });
    }

    // Адрес Telegram и протокол задаём явно.
    const target = new URL("https://api.telegram.org");
    target.pathname = url.pathname;
    target.search = url.search;

    // Передаём только необходимые заголовки.
    const headers = new Headers();

    for (const name of ["Content-Type", "Content-Encoding", "Accept"]) {
      const value = req.headers.get(name);
      if (value !== null) {
        headers.set(name, value);
      }
    }

    try {
      const upstream = await fetch(target, {
        method: req.method,
        headers,
        body: req.method === "POST" ? req.body : undefined,
        redirect: "manual",
        cache: "no-store",
      });

      const response = new Response(upstream.body, upstream);
      response.headers.set("Cache-Control", "no-store");

      return response;
    } catch {
      // Не возвращаем подробности ошибки, содержащие URL с токеном.
      return new Response("Bad gateway", {
        status: 502,
        headers: { "Cache-Control": "no-store" },
      });
    }
  },
};
```

Адрес Worker'а показан на его странице: `https://tg-proxy.<ваш-поддомен>.workers.dev`.

## 2. Проверить с сервера мониторинга

В Bash задайте адрес своего Worker и введите токен бота после приглашения. Так токен не попадёт в историю команд или аргументы `curl`.

```bash
worker_url='https://tg-proxy.<ваш-поддомен>.workers.dev'
read -r -s -p 'Токен бота: ' bot_token
printf '\n'
curl -sS --connect-timeout 10 --max-time 20 --write-out '\nHTTP %{http_code}\n' --config - <<EOF
url = "${worker_url}/bot${bot_token}/getMe"
EOF
unset bot_token
```

Ответ `HTTP 200` с `"ok":true` означает, что запрос прошёл через Worker до Telegram. Запрос с другого IP получит `403 Forbidden`.

## 3. Подключить в srvmon

В `/opt/srvmon/.env` на сервере мониторинга добавьте строку (без `/` в конце):

```bash
SRVMON_TELEGRAM_API=https://tg-proxy.<ваш-поддомен>.workers.dev
```

и перезапустите сервер:

```bash
cd /opt/srvmon && docker compose up -d server
```

Деплой (`remote-deploy.sh`) этот параметр не трогает, он переживает обновления. Дальше подключите бота как обычно: алерты → telegram-бот → токен → «сохранить» → `/start` боту → «использовать этот чат» → «отправить тест».

## Если не работает

- **Worker отвечает `403 Forbidden`.** Сверьте `ALLOWED_IP` с исходящим IP подключения к Worker. Учитывайте IPv4 и IPv6, NAT и прокси. Если адрес изменился, обновите `ALLOWED_IP` и заново разверните Worker.
- **Worker отвечает `502 Bad gateway`.** Повторите проверку `getMe` и проверьте статус запроса Worker к Telegram в Cloudflare. URL запроса содержит токен бота.
- **`curl` из шага 2 завершается по таймауту.** Некоторые провайдеры режут TLS-рукопожатие с постквантовым обменом ключей (ClientHello не помещается в один пакет). srvmon использует классический обмен X25519. Повторите проверку с `curl --curves X25519 ...` (curl 7.73+).
- **`*.workers.dev` заблокирован целиком.** Привяжите к Worker'у свой домен, заведённый в Cloudflare: страница Worker'а → **Settings** → **Domains & Routes** → **Add** → **Custom domain** (например `tg.example.com`), и укажите его в `SRVMON_TELEGRAM_API`.
- **В панели по-прежнему «нет связи с Bot API».** В `/opt/srvmon` проверьте значение `SRVMON_TELEGRAM_API` в контейнере и последние строки журнала сервера.

  ```bash
  docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' "$(docker compose ps -q server)" | grep '^SRVMON_TELEGRAM_API='
  docker compose logs --tail=50 server
  ```
