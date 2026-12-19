# Projeto WordPress — CV (Mafalda Costa)

Este repositório contém a configuração e os dados do site pessoal (CV) desenvolvido em **WordPress** utilizando **Docker Compose** (WordPress, MySQL e phpMyAdmin), no âmbito da Ficha Laboratorial n.º 6 de Engenharia de Software (Iscte).

## Informações da Aluna
- **Nome:** Mafalda Costa
- **Número de Aluno:** 122714
- **Repositório:** https://github.com/LEI-122714/WordPress

## Arquitetura e Serviços
A aplicação é composta por 3 contentores ligados através de uma rede interna (`back`):
- **`wordpress`**: Sistema de Gestão de Conteúdos (CMS) acessível na porta **80** (`http://localhost`).
- **`db`**: Base de dados **MySQL** (`wordpress`) com persistência no volume `db_data` e importação automática de `./db/backup.sql` na primeira execução.
- **`phpmyadmin`**: Interface de administração da base de dados acessível na porta **8081** (`http://localhost:8081`).

## Estrutura do Repositório
```text
WordPress/
├── docker-compose.yml   # Orquestração dos 3 contentores (WordPress, MySQL, phpMyAdmin)
├── db/
│   └── backup.sql       # Backup (mysqldump) da base de dados wordpress
├── wp-content/          # Temas, plugins e uploads do site
└── README.md            # Documentação e credenciais de acesso
git clone [https://github.com/LEI-122714/WordPress.git](https://github.com/LEI-122714/WordPress.git)
cd WordPress


MYSQL_ROOT_PASSWORD=antonio2
MYSQL_USER=wp_user
MYSQL_PASSWORD=wp_password
docker compose up -d
