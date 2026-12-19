# Projeto WordPress — CV (Mafalda Costa)

Site pessoal (CV) desenvolvido em **WordPress** com **Docker Compose** (WordPress, MySQL e phpMyAdmin), no âmbito da Ficha Laboratorial n.º 6 de Engenharia de Software (Iscte).

## Informações da Aluna
- **Nome:** Mafalda Costa
- **Número de Aluno:** 122714
- **Repositório:** https://github.com/LEI-122714/WordPress

## Arquitetura e Serviços
A aplicação é composta por 3 contentores ligados através de uma rede interna (`back`):
- **`wordpress`**: CMS acessível na porta **`80`** (`http://localhost`).
- **`db`**: Base de dados **MySQL** (`wordpress`) com persistência no volume `db_data` e importação automática de `./db/backup.sql` na primeira execução.
- **`phpmyadmin`**: Interface de administração da base de dados acessível na porta **`8081`** (`http://localhost:8081`).

## Estrutura do Repositório
```text
WordPress/
├── docker-compose.yml   # Orquestração dos 3 contentores
├── db/
│   └── backup.sql       # Backup (mysqldump) da base de dados wordpress
├── wp-content/          # Temas, plugins e uploads do site
└── README.md            # Documentação e credenciais de acesso
```

## Credenciais de Acesso e Portas

### WordPress (Site e Painel de Administração)
- **Site (CV):** `http://localhost` (porta **`80`**)
- **Admin (`wp-admin`):** `http://localhost/wp-admin/`
- **Utilizador:** `admin`
- **Password:** `tk$bq)vpmtj3%g4p7U`

### phpMyAdmin (Base de Dados)
- **URL:** `http://localhost:8081` (porta **`8081`**)
- **Utilizador:** `root`
- **Password:** definida no ficheiro `.env` (`MYSQL_ROOT_PASSWORD`)

## Como Executar Localmente
1. Clonar o repositório:
   ```bash
   git clone [https://github.com/LEI-122714/WordPress.git](https://github.com/LEI-122714/WordPress.git)
   cd WordPress
   ```
2. Criar o ficheiro `.env` na raiz do projeto:
   ```env
   MYSQL_ROOT_PASSWORD=antonio2
   MYSQL_USER=wp_user
   MYSQL_PASSWORD=wp_password
   ```
3. Iniciar os contentores:
   ```bash
   docker compose up -d
   ```
4. Aceder a `http://localhost` para visualizar o CV ou a `http://localhost/wp-admin/` para gerir o site.
