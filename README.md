# Desafio 01/2026 — Igreja Betânia Digital

## Contexto
A igreja precisa de uma solução digital simples para apresentar sua história, divulgar eventos, receber inscrições e organizar boletins informativos.

O desafio é construir uma aplicação web funcional, documentada e fácil de rodar localmente.

---

## Objetivo
Criar um site institucional para a igreja com:

1. páginas institucionais;
2. eventos e formulário de inscrição;
3. armazenamento em banco de dados;
4. área administrativa simples;
5. boletins em PDF;
6. documentação de instalação, arquitetura e fluxos.

---

## Escopo obrigatório

### 1. Site institucional
O site deve ter, no mínimo:

- página inicial;
- sobre a igreja;
- ministérios ou áreas de atuação;
- horários/atividades regulares;
- contato/localização;
- página de eventos;
- página de boletins.

### 2. Eventos e inscrições
O sistema deve permitir:

- listar eventos disponíveis;
- visualizar detalhes de um evento;
- preencher formulário de inscrição;
- salvar inscrição no banco de dados;
- listar inscrições em uma área administrativa simples.

Campos mínimos da inscrição:

- nome;
- e-mail;
- telefone;
- evento;
- observações;
- data de inscrição;
- status da inscrição.

### 3. Boletins
O sistema deve permitir:

- listar boletins por data, ano ou título;
- visualizar o PDF dentro do site;
- baixar o PDF;
- cadastrar informações básicas do boletim no banco.

Campos mínimos do boletim:

- título;
- ano;
- número;
- data;
- descrição;
- arquivo PDF;
- status: rascunho ou publicado.

### 4. Banco de dados
O projeto deve ter tabelas/coleções para:

- eventos;
- inscrições;
- boletins.

### 5. Documentação
O repositório da solução deve conter:

- README ensinando a rodar localmente;
- stack utilizada;
- variáveis de ambiente;
- modelagem básica do banco;
- fluxo de inscrição em evento;
- fluxo de publicação de boletim;
- prints ou exemplos de uso.

---

## Diferenciais

Não são obrigatórios, mas contam pontos extras:

- Docker ou Docker Compose;
- autenticação para área administrativa;
- filtros de inscrições;
- upload real de PDF;
- boletim escrito em Markdown;
- geração de PDF a partir do Markdown;
- testes automatizados;
- deploy;
- documentação dos prompts utilizados com IA.

---

## Uso de IA
É permitido usar IA durante o desenvolvimento.

Será considerado ponto positivo quando o participante:

- registrar os prompts utilizados;
- explicar onde a IA ajudou;
- revisar manualmente o código gerado;
- não entregar código sem entender.

Use o template em `templates/prompts-utilizados.md`.

---

## Entregáveis
O participante deve entregar:

1. Pull Request no GitHub;
2. aplicação funcionando;
3. banco configurado;
4. README completo;
5. documentação mínima;
6. prints, vídeo curto ou link de deploy, se houver.

---

## Níveis de entrega

### Entrega mínima
- Site institucional;
- página de eventos;
- formulário funcionando;
- dados salvos no banco;
- README com instalação.

### Entrega esperada
- Área administrativa simples;
- listagem de inscrições;
- listagem de boletins;
- visualização de PDF no site;
- documentação dos fluxos.

### Entrega destaque
- Docker funcionando;
- upload de PDF;
- boletim em Markdown;
- geração de PDF;
- autenticação;
- testes;
- deploy;
- prompts de IA documentados.

---

## Critérios de avaliação

A avaliação considera:

- funcionamento da aplicação;
- organização do código;
- qualidade da interface;
- uso correto do banco de dados;
- clareza do README;
- documentação dos fluxos;
- qualidade do Pull Request;
- diferenciais implementados.

Veja mais detalhes em `docs/avaliacao.md`.
