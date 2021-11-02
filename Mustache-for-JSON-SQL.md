## Instalação

```sh
sudo apt install  postgresql-plpython3-13

# pegadinha no path de instalação do módulo, ver https://stackoverflow.com/a/69811157/287948
sudo su
cd ~
umask 022
sudo pip3 install  chevron
```

No SQL:
```sql
create extension plpython3u;
-- select * from pg_language;
CREATE or replace FUNCTION py3_return_version() RETURNS text AS $$
  import sys
  return sys.version
$$ LANGUAGE plpython3u;

CREATE FUNCTION lixo_chevron_test() RETURNS text AS $$
  import chevron
  return chevron.render('Hello, {{ mustache }}!', {'mustache': 'World'})
$$ LANGUAGE plpython3u;

CREATE or replace FUNCTION mustache_render(tpl text,i json) RETURNS text AS $$
  import chevron
  return chevron.render(tpl,i) # deu pau, precisa converter JSON em estrutura Python
$$ LANGUAGE plpython3u;

CREATE or replace FUNCTION mustache_render(tpl text,i jsonB) RETURNS text AS $$
  import chevron
  return chevron.render(tpl,i) # deu pau, precisa converter JSON em estrutura Python
$$ LANGUAGE plpython3u;
```

Por hora lixo_chevron_test() funciona, mas `select mustache_render('Hello, {{ mustache }}!', '{"mustache":"World"}'::json);` ignora o JSON e JSONB, precisa converter para representação interna do Python.


