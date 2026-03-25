# Projeto Todo (Django)

Este projeto foi desenvolvido utilizando **Django** e **Bootstrap**.

## Requisitos

* Python 3
* Node.js e npm

---

## 1. Clonar o projeto

```bash
git clone <url-do-repositorio>
cd projeto_todo
```

---

## 2. Criar ambiente virtual

```bash
python3 -m venv venv
```

Ativar o ambiente:

Linux / Mac:

```bash
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

---

## 3. Instalar dependências do Python

```bash
pip install -r requirements.txt
```

---

## 4. Instalar dependências do Node

```bash
npm install
```

---

## 5. Aplicar migrações do banco

```bash
python todo/manage.py migrate
```

---

## 6. Rodar o servidor

```bash
python todo/manage.py runserver
```

O projeto ficará disponível em:

```
http://127.0.0.1:8000
```
