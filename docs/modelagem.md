# Modelagem base sugerida

A stack é livre. Esta modelagem é apenas uma referência.

## Tabela: events

| Campo | Tipo sugerido | Observação |
|---|---|---|
| id | uuid/int | identificador |
| title | string | nome do evento |
| description | text | descrição |
| event_date | datetime/date | data do evento |
| location | string | local |
| status | string | draft, published, closed |
| created_at | datetime | criação |
| updated_at | datetime | atualização |

## Tabela: registrations

| Campo | Tipo sugerido | Observação |
|---|---|---|
| id | uuid/int | identificador |
| event_id | uuid/int | vínculo com evento |
| name | string | nome do inscrito |
| email | string | e-mail |
| phone | string | telefone |
| notes | text | observações |
| status | string | pending, confirmed, canceled |
| created_at | datetime | data da inscrição |

## Tabela: bulletins

| Campo | Tipo sugerido | Observação |
|---|---|---|
| id | uuid/int | identificador |
| title | string | título do boletim |
| year | int | ano |
| number | int | número |
| date | date | data do boletim |
| description | text | resumo |
| pdf_url | string | caminho do PDF |
| markdown_path | string | opcional |
| status | string | draft, published |
| created_at | datetime | criação |
| updated_at | datetime | atualização |
