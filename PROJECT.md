# dogovor-dance — рабочие заметки

## Как снять сайт `/dogovor-model/`

Сайт-витрина расчёта (`site/index.html`) живёт под nginx по адресу
`http://206.189.55.31/dogovor-model/` с basic auth (логин `denis`).
Источник — папка `site/` внутри проекта, файл не копировался в `/var/www`.

### Полная очистка одним заходом

```bash
# 1. Снести nginx-конфиг и перезагрузить nginx
sudo rm -f /etc/nginx/sites-enabled/dogovor-model /etc/nginx/sites-available/dogovor-model
sudo nginx -t && sudo systemctl reload nginx

# 2. Снять ACL для www-data (точечные права, выставленные при установке)
sudo setfacl -x u:www-data /home/AgentOS/projects/dogovor-dance/site/index.html
sudo setfacl -x u:www-data /home/AgentOS/projects/dogovor-dance/site/.htpasswd
sudo setfacl -x u:www-data /home/AgentOS/projects/dogovor-dance/site
sudo setfacl -x u:www-data /home/AgentOS/projects/dogovor-dance
sudo setfacl -x u:www-data /home/AgentOS

# 3. Удалить файл паролей
rm -f /home/AgentOS/projects/dogovor-dance/site/.htpasswd

# 4. (опционально) Удалить саму папку site/
rm -rf /home/AgentOS/projects/dogovor-dance/site
```

### Проверка, что всё снято

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://206.189.55.31/dogovor-model/
# Ожидаемо: 404 (или 200 со страницей default nginx, если nginx ещё стоит)
```

### Если нужно вообще убрать nginx с сервера

```bash
sudo systemctl disable --now nginx
sudo apt-get purge -y nginx nginx-common apache2-utils
sudo apt-get autoremove -y
```
