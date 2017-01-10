Bem vindo ao rebu-server


# Instalação


## Dependências

### Software

* [ruby](https://www.ruby-lang.org/pt/) 2.3.0 (Dica: você pode usar um gerenciador como o [RVM](https://rvm.io/))
* [redis](https://redis.io/)
* [postgres](https://www.postgresql.org). Versão 9.5+ - Dica: Em sistemas linux foi necessária a instalação da biblioteca postgresql-server-dev-X.Y 
* rmagick - Dica: necessário a libmagickwand-dev - em ubuntu: apt-get install libmagickwand-dev


### Sistemas externos

* [Pagarme](https://pagar.me/) Sistema para recebimentos
* [MailChimp](https://mailchimp.com/) Sistemas para envio de emails
* [Sendgrid](https://www.sendgrid.com/)


## Instalando

Se não tiver o bundler, faça sua instalação:

gem install bundler

Na pasta do sistema, faça a instalação das outras dependências ruby com o comando:

bundle install
